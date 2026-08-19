# Storage Architecture

This document describes the storage model for Agent Substrate actors across the two
supported sandbox runtimes (`gvisor` and `microvm`). It covers volume types, host
path layout, the CSI plugin abstraction, the full volume lifecycle, how each runtime
exposes volumes to its workload, and the snapshot semantics.

Last updated against upstream `main`.

## Architecture diagram

```mermaid
flowchart TB
    subgraph User["User / K8s API"]
        AT[ActorTemplate<br/>spec.volumes]
    end

    subgraph CP["Control plane (ateapi)"]
        V1["initialActorVolumes()"]
        V2["createActorVolumes()"]
        V3["ensureVolumesAttached()"]
        V4["deleteActorVolumes()"]
        VR[VolumePluginRegistry]
        SC[StorageClass Lister]
    end

    subgraph WP["Worker plane (atelet)"]
        M1["mountExternalVolumes()"]
        M2["unmountExternalVolumes()"]
        M3["prepareOCIBundles()<br/>DurableDir preparation"]
        VP[CSI plugin worker]
    end

    subgraph CSI["CSI infrastructure"]
        C1[CSI Controller<br/>Create/Delete/Attach/Detach]
        C2[CSI Node<br/>NodeStage/Publish]
    end

    subgraph GV["gVisor runtime (ateom-gvisor)"]
        G1[runsc create/start/restore]
        G2[gofer bind mount]
        G3[container /mnt/data]
    end

    subgraph MV["micro-VM runtime (ateom-microvm)"]
        MV1[cloud-hypervisor]
        MV2[virtiofsd kataShared<br/>rootfs lower]
        MV3[virtiofsd ateDurable<br/>DurableDir share]
        MV4[virtio-fs in guest]
        MV5[bind mount in container]
        MV6[checkpoint: durable-dir.tar]
    end

    AT -->|"ExternalVolumeTemplate"| V1
    AT -->|"DurableDir"| M3
    V1 --> V2 --> VR -->|"CreateVolume"| C1
    V2 -->|"storage_volume_id + volume_context"| V3
    V3 -->|"AttachVolume"| C1
    WP -->|"Run/Restore"| M1
    M1 --> VP -->|"NodeStage/Publish"| C2 -->|"mount to"| HP[host: /var/lib/ateom-gvisor/actors/<uid>/volumes/<vol>]

    WP --> G1
    HP --> G2 --> G3
    M3 --> GD[host: /var/lib/ateom-gvisor/actors/<uid>/durable-dir/<vol>] --> G2 --> G3

    WP --> MV1
    HP -.->|"(after #840) bind into SharedDir/csi"| MV2
    GD -->|"(before #840) dedicated virtiofsd ateDurable<br/>(after #840) bind into SharedDir/durable"| MV3
    MV2 --> MV4
    MV3 --> MV4
    MV4 --> MV5
    MV5 --> G3

    CP -->|actor delete| V4 --> VR -->|"DeleteVolume"| C1
    MV -->|pause / Data scope| MV6
```

## Volume types

An `ActorTemplate.spec.volumes` entry declares one of two sources
(`pkg/api/v1alpha1/actortemplate_types.go`):

| Type | Source | Lifecycle | Runtime support |
|---|---|---|---|
| `DurableDir` | Per-actor host directory | Created/deleted with the actor; participates in snapshots | gVisor + microVM |
| `ExternalVolumeTemplate` | CSI dynamic provisioning via `StorageClassName` | Independent PV; `DeleteVolume` on actor delete | gVisor only |

Validation rules:

- Every declared volume must be mounted by at least one container.
- `sandboxClass: microvm` **rejects** `ExternalVolumeTemplate` at admission (CEL rule).
- `sandboxClass: gvisor` **rejects** `onResume.fromData: Golden`.

### Snapshot scopes

`ActorTemplate.spec.snapshotsConfig.onPause` and `.onCommit` accept:

- `Full` — process memory + full rootfs delta + durable data.
- `Data` — only durable data (DurableDir-typed volumes).

`onResume.fromData` accepts `ColdBoot` (fresh OCI image + restored durable data) or
`Golden` (template's golden snapshot + restored durable data). `Golden` is micro-VM only.

## Host path layout

Base path: `/var/lib/ateom-gvisor` (`internal/ateompath/ateompath.go`).

Per-actor: `/var/lib/ateom-gvisor/actors/<actorUID>/`

```
actors/<actorUID>/
├── bundles/                    # OCI bundle per container
├── checkpoint-state/           # checkpoint staging
├── restore-state/              # snapshot download staging
├── local-checkpoint/           # pause snapshots
├── durable-dir/                # DurableDir volume data
│   └── <volumeName>/
├── volumes/                    # External (CSI) volume mount points
│   └── <volumeName>/
├── durable-dir.tar             # micro-VM DATA snapshot payload
└── sandbox-assets.json         # current runtime asset record
```

CSI staging directory: `/var/lib/ateom-gvisor/staging/<volumeID>`

## Volume plugin abstraction

`internal/volume/plugin.go` defines two interfaces:

```go
type VolumePluginControlPlane interface {
    DriverName(ctx context.Context) (string, error)
    CreateVolume(ctx context.Context, name, capacity, driverName string,
        parameters map[string]string) (volumeID string, volumeContext map[string]string, err error)
    DeleteVolume(ctx context.Context, volumeID string) error
    AttachVolume(ctx context.Context, volumeID, node string) error
    DetachVolume(ctx context.Context, volumeID, node string) error
}

type VolumePluginWorkerPlane interface {
    MountVolume(ctx context.Context, volumeID, targetPath string,
        volumeContext map[string]string) error
    UnmountVolume(ctx context.Context, volumeID, targetPath string) error
}
```

The production implementation is `internal/volume/csi/plugin.go`, which maps to
standard CSI RPCs:

| Substrate | CSI |
|---|---|
| `CreateVolume` | `CreateVolume` |
| `DeleteVolume` | `DeleteVolume` |
| `AttachVolume` | `ControllerPublishVolume` |
| `DetachVolume` | `ControllerUnpublishVolume` |
| `MountVolume` | `NodeStageVolume` + `NodePublishVolume` |
| `UnmountVolume` | `NodeUnpublishVolume` + `NodeUnstageVolume` |

`CSIDriverConfig` CRD (`pkg/api/v1alpha1/csidriverconfig_types.go`) tells the control
plane how to reach the CSI controller (`controllerEndpoint`) and lets the worker override
the node socket path (`nodeSocketOverride`).

## Volume lifecycle

### 1. Provisioning (control plane)

`cmd/ateapi/internal/controlapi/volumes.go`:

- `initialActorVolumes()` runs at actor creation. For every `ExternalVolumeTemplate` in
  the template, it looks up the `StorageClass` and emits an `ExternalVolume` record in
  `PENDING` state (`actor.go:85`).
- `createActorVolumes()` runs on resume. For each `PENDING` volume it resolves the CSI
  driver via `VolumePluginRegistry.GetPlugin()` and calls `CreateVolume(name =
  substrate-<actorUID>-<volumeName>)`. The returned `storage_volume_id`, `volume_type`,
  and `volume_context` are persisted on the actor.
- `ensureVolumesAttached()` runs on resume and calls `AttachVolume()` for each mounted
  external volume against the assigned worker's node.
- `deleteActorVolumes()` runs on actor delete and calls `DeleteVolume()` for each
  external volume. If creation never completed (no `storage_volume_id`), it falls back to
  the synthetic `substrate-<actorUID>-<volumeName>` id.
- `detachActorVolumes()` runs on suspend and calls `DetachVolume()` before the actor
  moves to `SUSPENDED`.

### 2. Mounting / unmounting (worker plane)

`cmd/atelet/volumes.go`:

- `mountExternalVolumes()` runs during `Run`, `Restore`, and effectively at resume. For
  each external volume, it creates `ateompath.VolumeHostPath(actorUID, volName)` and
  calls `plugin.MountVolume(volumeID, hostPath, volumeContext)`.
- `unmountExternalVolumes()` runs during `Checkpoint` before actor directories are reset.

Durable-dir volumes do not go through CSI. `atelet.prepareOCIBundles()` creates
`ateompath.DurableDirVolumeMountPoint(actorUID, volName)` and, for gVisor, declares
them via `dev.gvisor.spec.mount.<name>.*` OCI annotations so the gofer bind-mounts them
into the sandbox.

### 3. Snapshot

`cmd/ateom-microvm/checkpoint.go` drives micro-VM snapshots; `cmd/atelet/main.go`
drives gVisor ones via runsc.

| Scope | gVisor | micro-VM |
|---|---|---|
| `Full` | runsc checkpoint (memory + filesystem image including durable dirs) | cloud-hypervisor memory snapshot + `durable-dir.tar` |
| `Data` | gVisor filesystem image of durable dirs only | `durable-dir.tar` only — no VM snapshot |

micro-VM resume paths:

- `Full`: relaunches cloud-hypervisor from the snapshot.
- `ColdBoot` (from `Data`): cold-boots from the OCI image with `untarDurableVolumes()`
  pre-populating the durable-dir directory.
- `Golden` (from `Data`): restores the template's golden snapshot, then overlays the
  actor's durable data.

## Runtime comparison

| Aspect | gVisor | micro-VM |
|---|---|---|
| **DurableDir mechanism** | gofer bind-mounts the host directory via `dev.gvisor.spec.mount.*` annotations | Second virtiofsd (`ateDurable`) serves the host durable-dir directory; guest bind-mounts each volume |
| **Rootfs writes** | Captured in the gVisor checkpoint image | Live in guest tmpfs upper, ride along in the CH memory snapshot |
| **External (CSI) volume** | Supported — CSI mount on host, bind-mount into the sandbox | Rejected at admission (microVM support is in-flight, see below) |
| **Snapshot scope `Data`** | gVisor fs image of durable data | `durable-dir.tar` only |
| **`onResume.fromData: Golden`** | Rejected at admission | Supported: golden CH snapshot + restored durable data |
| **virtiofsd count** | n/a (gofer) | 2: rootfs lower (`kataShared`, cache=always) + durable (`ateDurable`, cache=auto) |

### micro-VM virtiofsd topology

```
host                                  guest
┌─────────────────────────────────┐   ┌──────────────────────────────────┐
│ SharedDir(actorUID)/            │   │ /run/kata-containers/shared/     │
│   <cid>/rootfs   ────── virtio ─┼──►│   containers/<cid>/rootfs  (RO)  │
│                                 │fsd│                                  │
│                                 │ 1 │                                  │
│ DurableDirVolumeMountsDir/      │   │ /run/ateom-durable/              │
│   <volName>/      ────── virtio ┼──►│   <volName>/                     │
│                         fsd 2   │   │   ─── bind ──► container path    │
└─────────────────────────────────┘   └──────────────────────────────────┘
```

`SharedDir` is served with `--cache=always` (strictly read-only).
`DurableDirVolumeMountsDir` is served with `--cache=auto` (writable; host contents
change underneath the guest on snapshot restore, so `always` would serve stale data).

## In-flight: PR #840 (micro-VM CSI support)

Upstream PR #840 (local branch `qwen-review/pr-840`, commit `46df5c8c`) enables
external volumes for micro-VM and simplifies the runtime's volume sharing topology.

Key changes:

1. **Removes the microVM `ExternalVolumeTemplate` rejection CEL rule.**
2. **Collapses the durable-dir share into the single `kataShared` virtiofsd.**
   Instead of a second virtiofsd, durable-dir contents are bind-mounted into
   `SharedDir(actorUID)/durable` on the host, so both durable and CSI volumes ride on
   the one share.
3. **Adds a CSI mount path.** `cmd/ateom-microvm/csi.go` introduces
   `stageCsiVolumes()` which bind-mounts `ateompath.VolumesDir(actorUID)` into
   `SharedDir(actorUID)/csi`; in-guest, containers bind-mount from
   `kata.GuestCSIVolumeDir(volume)`.
4. **Extends the ateompb workload spec.** `Container` gains a `CsiVolumeMounts`
   field; `buildAteomWorkloadSpec()` in atelet splits durable-dir and external mounts.
5. **Relaxes the Data-scope snapshot contract.** When the actor has only CSI volumes
   (no durable-dirs), checkpoint with `Data` scope may produce zero snapshot files —
   atelet's `shouldHaveSnapshots()` special-cases this so the empty-result check does
   not fire a `DataLoss` error.
6. **Tightens admission.** New CEL rule requires every `volumeMount` to reference a
   volume defined in `spec.volumes`, and the `Volumes` list is now `listType=map`
   keyed on `name` to reject duplicates.

After #840, the micro-VM host-side virtiofsd topology becomes:

```
host                                  guest
┌─────────────────────────────────┐   ┌──────────────────────────────────┐
│ SharedDir(actorUID)/            │   │ /run/kata-containers/shared/     │
│   <cid>/rootfs   ────── virtio ─┼──►│   containers/<cid>/rootfs  (RO)  │
│   durable/                      │fsd│   /run/ateom-durable/<vol>       │
│   csi/           ────── bind ──►│ 1 │   /run/ateom-csi/<vol>           │
│                                 │   │   ─── bind ──► container path    │
└─────────────────────────────────┘   └──────────────────────────────────┘
```

## Known TODOs

From the code:

- `cmd/atelet/volumes.go:69` and `cmd/ateapi/internal/controlapi/volumes.go:145` —
  unify control-plane and worker-plane volume plugin lookup and error handling.
- `internal/volume/csi/plugin.go:113` — query CSI driver capabilities ahead of time to
  avoid calling unimplemented methods and producing noisy logs.
- `internal/volume/csi/plugin.go:125` — extend the interface to propagate
  `PublishContext` from controller publish through to node publish when required.
- `internal/volume/csi/plugin.go:236` — support access modes other than the hardcoded
  `SingleNodeWriter` (e.g. `ReadWriteMany`, `ReadOnlyMany`).
- `pkg/api/v1alpha1/csidriverconfig_types.go:34` — harden endpoint validation to
  reject invalid or unsafe URIs.

## Roadmap items

From `docs/roadmap.md`:

- Policies for snapshot retention and automated cleanup.
- Peer-to-peer OCI and snapshot sharing.
- K8s projected volumes beyond ConfigMap.
- Storage model supported by external storage plugins (CSI drivers).
- Shared writeable storage across actors (e.g. NFS).
