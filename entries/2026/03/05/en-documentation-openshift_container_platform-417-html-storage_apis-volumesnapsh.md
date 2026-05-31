---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/volumesnapshotcontent-snapshot-storage-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-volumesnapsh.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:03



## Overview

VolumeSnapshotContent is a cluster-scoped Kubernetes resource (API group `snapshot.storage.k8s.io/v1`) that represents the actual "on-disk" snapshot object in the underlying storage system. It is the backend counterpart to a user-facing VolumeSnapshot, similar to how a PersistentVolume backs a PersistentVolumeClaim.

## Key Concepts

- **Cluster-scoped resource** — not namespaced; represents the physical snapshot on the storage backend
- **Bidirectional binding** — VolumeSnapshotContent binds to a VolumeSnapshot via `volumeSnapshotRef`, and the VolumeSnapshot must reference the VolumeSnapshotContent's name in `spec.volumeSnapshotContentName`
- **Deletion policies**: `Retain` (keep physical snapshot when VolumeSnapshot is deleted) and `Delete` (remove both the Kubernetes object and the physical snapshot)
- **Source types** — either dynamically provisioned from a `volumeHandle` (CSI volume ID) or pre-existing via a `snapshotHandle` (CSI snapshot ID); these are mutually exclusive and immutable after creation
- **CSI driver** — `spec.driver` must match the CSI driver's `GetPluginName()` return value
- **sourceVolumeMode** — alpha field; can be `Filesystem` or `Block`; immutable
- **Status fields**: `readyToUse` (boolean), `creationTime` (Unix nanoseconds as int64), `restoreSize` (bytes), `snapshotHandle`, `error`
- **restoreSize** — when restoring a volume from a snapshot, the volume size MUST NOT be smaller than `restoreSize`
- For dynamically provisioned snapshots, `deletionPolicy` is auto-filled from the VolumeSnapshotClass; for pre-existing snapshots, users MUST set it manually

## Commands and Syntax

**API endpoints:**
```
# Collection operations
GET/POST/DELETE  /apis/snapshot.storage.k8s.io/v1/volumesnapshotcontents

# Individual resource
GET/PUT/PATCH/DELETE  /apis/snapshot.storage.k8s.io/v1/volumesnapshotcontents/{name}

# Status subresource
GET/PUT/PATCH  /apis/snapshot.storage.k8s.io/v1/volumesnapshotcontents/{name}/status
```

**Required spec fields:** `deletionPolicy`, `driver`, `source`, `volumeSnapshotRef`

**Example source for pre-existing snapshot:**
```yaml
spec:
  source:
    snapshotHandle: "csi-snapshot-id-on-storage"
```

**Example source for dynamic provisioning:**
```yaml
spec:
  source:
    volumeHandle: "csi-volume-id"
```

## Relationships

- **VolumeSnapshot** — the user-facing namespaced object that binds to VolumeSnapshotContent (analogous to PVC→PV)
- **VolumeSnapshotClass** — defines the CSI driver and `deletionPolicy` used when dynamically provisioning snapshots; referenced by `volumeSnapshotClassName`
- **CSI Driver** — the `spec.driver` field ties the snapshot to a specific CSI storage driver
- **PersistentVolume / PersistentVolumeClaim** — snapshots are taken from volumes; restored volumes must be >= `restoreSize`
- **CSI Snapshotter Sidecar** — fills in dynamic snapshot fields (`creationTime`, `readyToUse`, `restoreSize`, `snapshotHandle`)

## Exam-Relevant Points

- VolumeSnapshotContent is **cluster-scoped** (no namespace), while VolumeSnapshot is **namespaced**
- The two deletion policies are **Retain** and **Delete** — know when each applies
- For **pre-existing snapshots**, you must manually specify `deletionPolicy` and provide `snapshotHandle` in `source`
- For **dynamic snapshots**, provide `volumeHandle` in `source`; the CSI snapshotter sidecar populates status fields
- **Bidirectional binding** is required: VolumeSnapshotContent → VolumeSnapshot (via `volumeSnapshotRef`) and VolumeSnapshot → VolumeSnapshotContent (via `volumeSnapshotContentName`)
- The `source` field is **immutable** after creation
- A restored volume's size must be **>= restoreSize**
- The API group is `snapshot.storage.k8s.io/v1`
- `creationTime` is stored as **Unix nanoseconds** (int64)

