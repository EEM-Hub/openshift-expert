---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/csidriver-storage-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-csidriver-st.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:59



## Overview

The CSIDriver resource (`storage.k8s.io/v1`) is a cluster-scoped (non-namespaced) Kubernetes object that describes a Container Storage Interface (CSI) volume driver deployed on an OpenShift cluster. It informs the attach/detach controller whether attach operations are needed and tells the kubelet whether pod information should be passed during mount operations.

## Key Concepts

- **CSIDriver objects are non-namespaced** — they are cluster-scoped resources
- **`spec` is the only required field** beyond standard metadata
- **`metadata.Name` must match** the name returned by the CSI driver's `GetPluginName()` call (max 63 chars, alphanumeric start/end)
- **`attachRequired`** (bool, immutable): Controls whether the attach/detach controller calls the attach volume interface; if `false`, attach is skipped
- **`fsGroupPolicy`**: Determines if volume ownership/permissions are changed before mount. Default is `ReadWriteOnceWithFSType` (fsGroup applied only when fstype is defined and access mode is ReadWriteOnce). Mutable since Kubernetes 1.29
- **`podInfoOnMount`** (bool, default `false`): When `true`, kubelet passes pod name, namespace, UID, and ephemeral flag as VolumeContext to `NodePublishVolume()`. Mutable since Kubernetes 1.29
- **`requiresRepublish`** (bool, default `false`): Enables periodic `NodePublishVolume` calls to reflect volume content changes (does not create new mount points)
- **`seLinuxMount`** (bool, default `false`): When `true`, driver supports `-o context` mount option for per-pod SELinux contexts on ReadWriteOncePod volumes
- **`storageCapacity`** (bool): When `true`, pod scheduling considers storage capacity reported via CSIStorageCapacity objects; late-bound provisioning pauses until capacity info is published
- **`tokenRequests`**: Allows CSI driver to receive pods' service account tokens via VolumeContext for authentication; each audience must be unique
- **`volumeLifecycleModes`** (immutable, beta): Supports `Persistent` (default, standard PV/PVC) and `Ephemeral` (inline volumes with pod lifecycle)

## Commands and Syntax

**API Group/Version:** `storage.k8s.io/v1`

**API Endpoints:**
```
# Collection operations
GET    /apis/storage.k8s.io/v1/csidrivers          # List CSIDrivers
POST   /apis/storage.k8s.io/v1/csidrivers          # Create CSIDriver
DELETE /apis/storage.k8s.io/v1/csidrivers          # Delete collection

# Individual resource operations
GET    /apis/storage.k8s.io/v1/csidrivers/{name}   # Read specific CSIDriver
PUT    /apis/storage.k8s.io/v1/csidrivers/{name}   # Replace CSIDriver
PATCH  /apis/storage.k8s.io/v1/csidrivers/{name}   # Partial update
DELETE /apis/storage.k8s.io/v1/csidrivers/{name}   # Delete specific CSIDriver
```

**Token VolumeContext format:**
```json
"csi.storage.k8s.io/serviceAccount.tokens": {
  "<audience>": {
    "token": "<token>",
    "expirationTimestamp": "<RFC3339 timestamp>"
  }
}
```

**Pod info VolumeContext keys (when `podInfoOnMount: true`):**
```
csi.storage.k8s.io/pod.name
csi.storage.k8s.io/pod.namespace
csi.storage.k8s.io/pod.uid
csi.storage.k8s.io/ephemeral
```

## Relationships

- **CSIStorageCapacity**: Created by drivers when `storageCapacity: true` to report available capacity for scheduling
- **VolumeAttachment**: Used by the attach/detach controller when `attachRequired: true`
- **PersistentVolume / PersistentVolumeClaim**: Standard volume lifecycle mode uses PV/PVC
- **CSIVolumeSource**: Used for ephemeral inline volumes (lifecycle mode `Ephemeral`)
- **ServiceAccount tokens**: Integrated via `tokenRequests` for driver authentication
- **SELinux contexts**: Integrated via `seLinuxMount` for ReadWriteOncePod volumes
- **Pod scheduling**: Affected by `storageCapacity` setting

## Exam-Relevant Points

- CSIDriver is **non-namespaced** (cluster-scoped)
- `attachRequired` and `volumeLifecycleModes` are **immutable** fields
- `fsGroupPolicy` and `podInfoOnMount` became **mutable in Kubernetes 1.29**
- Default `fsGroupPolicy` is `ReadWriteOnceWithFSType` — fsGroup only applied with a defined fstype and ReadWriteOnce access mode
- Two volume lifecycle modes: **Persistent** (default) and **Ephemeral** (inline, tied to pod lifecycle)
- `requiresRepublish` enables periodic republish but **does not create new mount points** for running containers
- `storageCapacity: true` causes **late-binding provisioning to pause** until CSIStorageCapacity objects are published
- The driver name in `metadata.Name` **must match** the CSI `GetPluginName()` return value

