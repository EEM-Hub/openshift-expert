---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/expanding-persistent-volumes
source: sources/en-documentation-openshift_container_platform-417-html-storage-expanding-persist.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:55

## Overview
This page covers how to expand (resize) persistent volumes (PVs) and persistent volume claims (PVCs) in OpenShift Container Platform 4.17. It addresses multiple volume types including CSI, FlexVolume, local volumes, and file-system-based volumes (GCE, EBS, Cinder), as well as recovery from failed expansion attempts.

## Key Concepts
- **Volume expansion must be explicitly enabled** — the `StorageClass` must have `allowVolumeExpansion: true` before any PVC can be expanded.
- **CSI volume expansion** does not support recovering from expansion failure or shrinking volumes.
- **FlexVolume expansion** requires the driver to set `RequiresFSResize: true`; expansion happens on pod restart.
- **File-system-based volume expansion** (GCE, EBS, Cinder) is a two-step process: cloud provider volume resize, then filesystem resize on the node when a new pod starts.
- **Local volume expansion** (via LSO) is a manual process: expand the device, update the PV's `.spec.capacity`, then update the PVC's `.spec.resources.requests.storage`.
- **`FileSystemResizePending`** condition is set on the PVC after the backend volume resizes but before the filesystem is resized; it clears once a pod mounts the volume and the filesystem resize completes.
- **Shrinking is not supported** — you cannot reduce a PVC's requested storage size.
- **FlexVolume plugins are not supported on control plane nodes**, so control-plane expansion of FlexVolume is not possible.

## Commands and Syntax

**Enable volume expansion on a StorageClass:**
```bash
oc edit storageclass <storage_class_name>
```
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
parameters:
  type: gp2
reclaimPolicy: Delete
allowVolumeExpansion: true
```

**Expand a PVC (set new size):**
```yaml
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: ebs
spec:
  storageClass: "storageClassWithFlagSet"
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 8Gi
```

**Check PVC resize status:**
```bash
oc describe pvc <pvc_name>
```

**Recovery from failed expansion:**
1. Set PV reclaim policy to `Retain`
2. Delete the PVC
3. Remove `claimRef` from the PV spec (marks PV as `Available`)
4. Re-create PVC with a valid size
5. Restore original reclaim policy on PV

## Relationships
- **StorageClass** — gatekeeper for expansion via `allowVolumeExpansion`
- **CSI drivers** — must natively support resize for CSI expansion to work
- **Dynamic provisioning** — required for CSI and FlexVolume expansion
- **Local Storage Operator (LSO)** — manual expansion workflow differs from dynamic provisioning
- **Pod lifecycle** — filesystem resize for file-system-based volumes only occurs when a pod mounts the volume
- **Reclaim policies** — `Retain` policy is critical during failure recovery to prevent data loss

## Exam-Relevant Points
- The `allowVolumeExpansion: true` field on `StorageClass` is a **prerequisite** for all volume expansion — know where it goes and that it defaults to false.
- **You cannot shrink** a PVC — only expand. A smaller value in `.spec.resources.requests.storage` is rejected.
- File-system-based expansion (EBS, GCE, Cinder) requires a **pod restart** to complete the filesystem resize on the node.
- CSI expansion does **not** support recovery from failure or shrinking.
- The **`FileSystemResizePending`** condition on a PVC indicates the backend resize is done but the filesystem hasn't been resized yet.
- Recovery from failed expansion involves changing the PV to `Retain`, deleting and re-creating the PVC, and clearing `claimRef` — know this multi-step procedure.
- FlexVolume is **not supported on control plane nodes**.
- Local volume expansion requires manually updating both the PV's `.spec.capacity` and the PVC's `.spec.resources.requests.storage`.

