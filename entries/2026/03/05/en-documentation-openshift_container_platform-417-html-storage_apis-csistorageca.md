---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/csistoragecapacity-storage-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-csistorageca.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:00



## Overview

CSIStorageCapacity is a Kubernetes storage API resource (`storage.k8s.io/v1`) that records the result of a CSI driver's GetCapacity call. It describes available storage capacity for a given StorageClass within a specific topology segment (e.g., zone or node). The kube-scheduler uses these objects for capacity-aware scheduling when placing PersistentVolumes.

## Key Concepts

- **Purpose**: Stores available capacity information reported by CSI drivers, enabling the scheduler to make informed decisions about where to provision new PersistentVolumes.
- **Topology-aware**: Capacity is reported per topology segment (e.g., per zone or per node), using `nodeTopology` as a LabelSelector.
- **StorageClass binding**: Each CSIStorageCapacity object is tied to a specific `storageClassName` (required, immutable field).
- **Capacity fields**:
  - `capacity` — available capacity in bytes (from CSI spec 1.2+).
  - `maximumVolumeSize` — largest single volume that can be created (from CSI spec 1.4.0+). The scheduler prefers this over `capacity` when both are present.
- **No capacity implied by**: no matching object existing, capacity being unset, or capacity being zero — all three mean "no capacity available."
- **Namespaced resource**: CSIStorageCapacity objects live within a namespace.
- **Immutable fields**: `storageClassName` and `nodeTopology` are immutable once set.
- **Naming convention**: Recommended name format is `csisc-<uuid>` or reverse-domain name ending with the CSI driver name.
- **Lifecycle**: If the referenced StorageClass no longer exists, the CSIStorageCapacity object is obsolete and should be removed by its creator.
- **Scheduler behavior**: Enabled when CSI driver opts in via `CSIDriverSpec.StorageCapacity`. Scheduler checks `MaximumVolumeSize` first, then falls back to `Capacity`; if both unset, assumes insufficient capacity.

## Commands and Syntax

**API Group**: `storage.k8s.io/v1`

**Key API Endpoints**:
```
# List all CSIStorageCapacity objects cluster-wide
GET /apis/storage.k8s.io/v1/csistoragecapacities

# Namespaced operations
GET    /apis/storage.k8s.io/v1/namespaces/{namespace}/csistoragecapacities
POST   /apis/storage.k8s.io/v1/namespaces/{namespace}/csistoragecapacities
DELETE /apis/storage.k8s.io/v1/namespaces/{namespace}/csistoragecapacities

# Single object operations
GET    /apis/storage.k8s.io/v1/namespaces/{namespace}/csistoragecapacities/{name}
PUT    /apis/storage.k8s.io/v1/namespaces/{namespace}/csistoragecapacities/{name}
PATCH  /apis/storage.k8s.io/v1/namespaces/{namespace}/csistoragecapacities/{name}
DELETE /apis/storage.k8s.io/v1/namespaces/{namespace}/csistoragecapacities/{name}
```

**Object spec fields**: `apiVersion`, `kind`, `metadata`, `storageClassName` (required), `capacity`, `maximumVolumeSize`, `nodeTopology`.

## Relationships

- **StorageClass**: Each CSIStorageCapacity references a StorageClass by name; the object becomes obsolete if the StorageClass is deleted.
- **CSIDriver**: CSI drivers opt into capacity-aware scheduling via `CSIDriverSpec.StorageCapacity`; the driver is responsible for creating/updating these objects.
- **PersistentVolumeClaim**: The scheduler uses CSIStorageCapacity to determine whether a node/topology can satisfy a PVC's requested size.
- **kube-scheduler**: Primary consumer — filters nodes based on reported capacity vs. requested volume size.
- **Node topology**: Uses Kubernetes label selectors to map capacity to specific nodes or topology domains (zones, regions).

## Exam-Relevant Points

- CSIStorageCapacity is a **namespaced** resource in API group `storage.k8s.io/v1`.
- The `storageClassName` field is **required** and **immutable**.
- The scheduler prefers `maximumVolumeSize` over `capacity` for filtering; if neither is set, the node is considered to have insufficient capacity.
- Capacity-aware scheduling must be **explicitly enabled** via `CSIDriverSpec.StorageCapacity` on the CSI driver.
- Three conditions all mean "no capacity": no object exists, capacity is unset, or capacity is zero.
- `nodeTopology` is **immutable** — if not set, storage is inaccessible; if empty, storage is accessible from all nodes.

