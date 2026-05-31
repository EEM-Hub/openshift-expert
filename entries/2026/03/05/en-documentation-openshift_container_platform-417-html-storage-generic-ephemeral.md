---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/generic-ephemeral-volumes
source: sources/en-documentation-openshift_container_platform-417-html-storage-generic-ephemeral.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:56

## Overview
Generic ephemeral volumes in OpenShift provide per-pod temporary storage similar to `emptyDir` volumes, but leverage any storage driver that supports persistent volumes and dynamic provisioning. They are defined inline in the pod spec, are automatically created when the pod starts, and are automatically deleted when the pod is removed.

## Key Concepts
- **Generic ephemeral volumes** are specified inline in the pod spec and follow the pod lifecycle (created/deleted with the pod)
- They work with any driver supporting persistent volumes and dynamic provisioning
- Storage can be local or network-attached
- Volumes can have a fixed size that pods cannot exceed
- Volumes may have initial data depending on driver and parameters
- Support snapshotting, cloning, resizing, and storage capacity tracking (driver-dependent)
- **Do not support offline snapshotting and resizing**
  - Azure Disk CSI driver: no resize support
  - Cinder CSI driver: no snapshot support
- The ephemeral volume controller automatically creates a PVC in the pod's namespace and deletes it when the pod is removed
- The pod is the **owner** of the auto-created PVCs; Kubernetes garbage collector handles cleanup
- Default storage class reclaim policy (`Delete`) causes volume deletion with PVC; using `Retain` creates quasi-ephemeral storage that outlives the pod

## Commands and Syntax
Pod spec with a generic ephemeral volume:
```yaml
kind: Pod
apiVersion: v1
metadata:
  name: my-app
spec:
  containers:
    - name: my-frontend
      image: busybox:1.28
      volumeMounts:
      - mountPath: "/mnt/storage"
        name: data
      command: [ "sleep", "1000000" ]
  volumes:
    - name: data
      ephemeral:
        volumeClaimTemplate:
          metadata:
            labels:
              type: my-app-ephvol
          spec:
            accessModes: [ "ReadWriteOnce" ]
            storageClassName: "gp2-csi"
            resources:
              requests:
                storage: 1Gi
```
- Key field: `volumes[].ephemeral.volumeClaimTemplate` — takes full PVC spec including labels, annotations, accessModes, storageClassName, and resource requests

## Relationships
- **emptyDir volumes**: Generic ephemeral volumes are similar but more capable (support any CSI driver, fixed sizes, snapshots)
- **PVCs and PVs**: Under the hood, these create real PVCs that follow standard PV binding and provisioning
- **Storage classes**: Volume binding mode matters — `WaitForFirstConsumer` is recommended so the scheduler can pick an appropriate node
- **CSI drivers**: Capabilities depend on the underlying CSI driver (Azure Disk, Cinder limitations noted)
- **Namespace quotas**: Standard PVC quotas still apply, preventing abuse
- **RBAC/Security**: Users can indirectly create PVCs by creating pods with ephemeral volumes, even without direct PVC create permissions — cluster admins should use admission webhooks if this is undesired

## Exam-Relevant Points
- Generic ephemeral volumes are defined under `volumes[].ephemeral.volumeClaimTemplate` in the pod spec
- PVC naming convention: `<pod-name>-<volume-name>` — naming collisions between pods/volumes in the same namespace can prevent pods from starting
- `WaitForFirstConsumer` binding mode is recommended for generic ephemeral volumes
- Pod owns the PVC → pod deletion triggers PVC deletion → volume deletion (with `Delete` reclaim policy)
- Users creating pods can indirectly create PVCs even without explicit PVC permissions — security consideration
- Azure Disk CSI: no ephemeral volume resize; Cinder CSI: no ephemeral volume snapshot
- Offline snapshotting and resizing are **not supported** for generic ephemeral volumes

