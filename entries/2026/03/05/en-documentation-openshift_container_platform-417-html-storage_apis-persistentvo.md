---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/persistentvolumeclaim-v1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-persistentvo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:00



## Overview
This page documents the PersistentVolumeClaim (PVC) v1 API resource in OpenShift Container Platform 4.17. A PVC is a user's request for and claim to a persistent volume. The page covers the full API specification (spec, status, conditions), data source references for volume population, volume resource requirements, and all REST API endpoints for CRUD operations on PVCs.

## Key Concepts
- **PersistentVolumeClaim (PVC)** is a namespaced resource representing a user's request for storage; it binds to a PersistentVolume (PV)
- **accessModes** define how the volume can be mounted (e.g., ReadWriteOnce, ReadOnlyMany, ReadWriteMany)
- **volumeMode** can be `Filesystem` (default, formatted with a filesystem) or `Block` (raw block device, no filesystem)
- **storageClassName** links the PVC to a specific StorageClass for dynamic provisioning
- **volumeName** is the binding reference to the specific PV backing the claim
- **selector** allows label-based filtering of which PVs can satisfy the claim
- **dataSource** vs **dataSourceRef**: both specify a source to populate volume data from, but `dataSourceRef` is more flexible — supports any non-core object, cross-namespace references (alpha), and preserves disallowed values as errors instead of silently dropping them
- **volumeAttributesClassName** (alpha) allows setting VolumeAttributesClass for CSI driver attributes; can be changed after creation unlike storageClassName
- **PVC phases**: `Pending` (not yet bound), `Bound` (bound to a PV), `Lost` (underlying PV no longer exists, data lost)
- **Volume resize statuses**: `ControllerResizeInProgress`, `ControllerResizeFailed`, `NodeResizePending`, `NodeResizeInProgress`, `NodeResizeFailed`
- **modifyVolumeStatus** tracks ControllerModifyVolume operations with states: `Pending`, `InProgress`, `Infeasible`
- **Feature gates**: `AnyVolumeDataSource` (beta) for dataSourceRef, `CrossNamespaceVolumeDataSource` (alpha) for cross-namespace refs, `RecoverVolumeExpansionFailure` (alpha) for allocated resource tracking, `VolumeAttributesClass` (alpha)

## Commands and Syntax
```yaml
# Example PVC spec structure
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
  namespace: my-namespace
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3-csi
  volumeMode: Filesystem
  resources:
    requests:
      storage: 10Gi
  # Optional: bind to specific PV
  volumeName: my-pv
  # Optional: clone from existing PVC or snapshot
  dataSource:
    kind: PersistentVolumeClaim
    name: source-pvc
```

**API Endpoints:**
| Endpoint | Methods | Scope |
|----------|---------|-------|
| `/api/v1/persistentvolumeclaims` | GET (list all) | Cluster-wide |
| `/api/v1/namespaces/{ns}/persistentvolumeclaims` | GET, POST, DELETE (collection) | Namespaced |
| `/api/v1/namespaces/{ns}/persistentvolumeclaims/{name}` | GET, PUT, PATCH, DELETE | Single resource |
| `/api/v1/namespaces/{ns}/persistentvolumeclaims/{name}/status` | GET, PUT, PATCH | Status subresource |

- `dryRun=All` parameter available on mutating operations
- `fieldValidation` parameter: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)

## Relationships
- **PersistentVolume (PV)**: PVCs bind to PVs; the `volumeName` field references the bound PV
- **StorageClass**: `storageClassName` determines dynamic provisioning behavior and storage backend
- **VolumeAttributesClass**: Optional alpha feature for CSI-driven volume attribute management
- **Pods**: Pods reference PVCs in their `volumes` section to mount persistent storage
- **VolumeSnapshot / DataSource**: PVCs can be pre-populated from snapshots or cloned from other PVCs via `dataSource`/`dataSourceRef`
- **CSI Drivers**: Handle volume creation, attachment, and attribute modification based on StorageClass and VolumeAttributesClass

## Exam-Relevant Points
- PVCs are **namespaced** resources; PVs are **cluster-scoped**
- Default `volumeMode` is `Filesystem` when not specified
- PVC has three phases: **Pending**, **Bound**, **Lost**
- `resources.requests.storage` specifies the minimum storage size requested
- `storageClassName` must match an existing StorageClass for dynamic provisioning; omitting it uses the default StorageClass
- `dataSource` only allows two specific object types; `dataSourceRef` is the more flexible replacement
- The `/status` subresource is separate — status updates go through the status endpoint
- PVC watch endpoints are deprecated in favor of using the `watch` query parameter on list operations
- Volume expansion is tracked through `allocatedResourceStatuses` and conditions with reason `Resizing`

