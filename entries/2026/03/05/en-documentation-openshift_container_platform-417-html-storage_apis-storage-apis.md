---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/storage-apis
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-storage-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:01

## Overview
This page catalogs the Kubernetes and OpenShift Storage API resources available in OpenShift Container Platform 4.17. It provides brief descriptions of each storage-related API object, their API groups, and their scope (namespaced vs. non-namespaced). These are the building blocks for provisioning, managing, and snapshotting persistent storage in an OpenShift cluster.

## Key Concepts

- **CSIDriver** (`storage.k8s.io/v1`) — Describes a CSI volume driver deployed on the cluster; used by the attach/detach controller to decide if attach is needed and by kubelet to decide if pod info is passed at mount time. Non-namespaced.
- **CSINode** (`storage.k8s.io/v1`) — Per-node object listing all CSI drivers installed; auto-populated by kubelet via the `node-driver-registrar` sidecar. Same name as the node. Has an OwnerReference to the node object.
- **CSIStorageCapacity** (`storage.k8s.io/v1`) — Stores capacity info from CSI `GetCapacity` calls per topology segment per StorageClass. Consumed by kube-scheduler for capacity-aware scheduling. Uses `MaximumVolumeSize` (preferred) or `Capacity` (fallback) to filter nodes.
- **PersistentVolume (PV)** (`v1`) — Cluster-wide storage resource provisioned by an administrator; analogous to a node.
- **PersistentVolumeClaim (PVC)** (`v1`) — A user's request for and claim to a PV.
- **StorageClass** (`storage.k8s.io/v1`) — Defines parameters for dynamic provisioning of PVs. Non-namespaced.
- **StorageState** (`migration.k8s.io/v1alpha1`) — Tracks the storage state of a specific resource (alpha API).
- **StorageVersionMigration** (`migration.k8s.io/v1alpha1`) — Represents a migration of stored data to the latest storage version (alpha API).
- **VolumeAttachment** (`storage.k8s.io/v1`) — Captures intent to attach/detach a volume to/from a node. Non-namespaced.
- **VolumeSnapshot** (`snapshot.storage.k8s.io/v1`) — User request to create a point-in-time snapshot of a PV or bind to an existing snapshot.
- **VolumeSnapshotClass** (`snapshot.storage.k8s.io/v1`) — Parameters for the underlying storage system when creating snapshots. Non-namespaced.
- **VolumeSnapshotContent** (`snapshot.storage.k8s.io/v1`) — The actual on-disk snapshot object in the underlying storage system.

## Commands and Syntax
No specific CLI commands are provided on this reference page. These are API object definitions typically interacted with via:
```bash
oc get pv
oc get pvc
oc get storageclass
oc get volumesnapshot
oc get csidriver
oc get csinode
oc get csistoragecapacity
oc get volumeattachment
oc get volumesnapshotclass
oc get volumesnapshotcontent
```

## Relationships

- **PV ↔ PVC**: PVs are cluster resources; PVCs are namespaced requests that bind to PVs.
- **StorageClass → PV**: StorageClasses enable dynamic provisioning of PVs.
- **CSIDriver → CSINode → CSIStorageCapacity**: CSIDriver describes the driver, CSINode tracks per-node driver info, CSIStorageCapacity reports available capacity per topology/StorageClass.
- **VolumeAttachment**: Bridges PVs to nodes (attach/detach lifecycle).
- **VolumeSnapshot → VolumeSnapshotContent → VolumeSnapshotClass**: Mirrors the PVC/PV/StorageClass pattern for snapshots. VolumeSnapshot is the user request, VolumeSnapshotContent is the backing object, VolumeSnapshotClass defines provider parameters.
- **CSIStorageCapacity → kube-scheduler**: Enables capacity-aware pod scheduling when `CSIDriverSpec.StorageCapacity` is enabled.

## Exam-Relevant Points

- **Scope matters**: CSIDriver, StorageClass, VolumeAttachment, VolumeSnapshotClass are **non-namespaced**. PVC and VolumeSnapshot are **namespaced**.
- **CSINode is auto-created** by kubelet via the `node-driver-registrar` sidecar — drivers don't create it directly.
- **CSIStorageCapacity** enables capacity-aware scheduling; scheduler checks `MaximumVolumeSize` first, falls back to `Capacity`, and if neither is set assumes insufficient capacity.
- The **three snapshot resources** (VolumeSnapshot, VolumeSnapshotClass, VolumeSnapshotContent) are all GA at `snapshot.storage.k8s.io/v1`.
- **StorageState and StorageVersionMigration** are `v1alpha1` (migration.k8s.io) — know that these are alpha-level APIs for storage migration.
- PV is described as "analogous to a node" — both are cluster-level resources representing physical/logical infrastructure.

