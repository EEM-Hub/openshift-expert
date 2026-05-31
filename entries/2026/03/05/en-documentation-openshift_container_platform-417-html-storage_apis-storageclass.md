---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/storageclass-storage-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-storageclass.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:01



## Overview

The StorageClass resource (`storage.k8s.io/v1`) defines parameters for a class of storage from which PersistentVolumes can be dynamically provisioned in OpenShift. StorageClasses are cluster-scoped (non-namespaced) objects that specify a provisioner, reclaim policy, volume binding mode, and other storage configuration options.

## Key Concepts

- **StorageClass is non-namespaced** — it is cluster-scoped; its name is stored in `ObjectMeta.Name`
- **`provisioner`** is the only required field — it indicates the type of volume plugin (e.g., `kubernetes.io/aws-ebs`, `kubernetes.io/gce-pd`, CSI driver names)
- **`reclaimPolicy`** controls what happens to dynamically provisioned PVs when released:
  - `Delete` (default for dynamic provisioning) — PV is deleted
  - `Retain` — PV is left in Released phase for manual reclamation
  - `Recycle` — PV is scrubbed and returned to the pool (legacy, limited support)
- **`volumeBindingMode`** controls when PVC binding and provisioning occur:
  - `Immediate` (default) — provision and bind as soon as PVC is created
  - `WaitForFirstConsumer` — delay until a Pod referencing the PVC is scheduled (topology-aware)
- **`allowVolumeExpansion`** — boolean indicating whether volumes of this class can be expanded
- **`allowedTopologies`** — restricts which node topologies can dynamically provision volumes (honored when VolumeScheduling feature is enabled)
- **`mountOptions`** — array of mount options (e.g., `["ro", "soft"]`); not validated at creation time — invalid options cause mount failures at runtime
- **`parameters`** — key-value map passed to the provisioner (provisioner-specific settings like `type`, `iopsPerGB`, etc.)

## Commands and Syntax

```bash
# List StorageClasses
oc get storageclasses

# Describe a specific StorageClass
oc describe storageclass <name>

# Create via YAML
oc apply -f storageclass.yaml
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/storage.k8s.io/v1/storageclasses` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/storage.k8s.io/v1/storageclasses/{name}` | GET, PUT, PATCH, DELETE |

**Example StorageClass YAML:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-storage
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

## Relationships

- **PersistentVolumeClaim (PVC)** — references a StorageClass by name via `storageClassName` to trigger dynamic provisioning
- **PersistentVolume (PV)** — dynamically created by the provisioner specified in the StorageClass
- **CSI Drivers** — modern provisioners are CSI drivers; the `provisioner` field matches the CSI driver name
- **Default StorageClass** — one StorageClass can be annotated as default (`storageclass.kubernetes.io/is-default-class: "true"`); PVCs without `storageClassName` use the default
- **Topology/Scheduling** — `WaitForFirstConsumer` and `allowedTopologies` interact with the scheduler to ensure volumes are provisioned in zones where Pods can run

## Exam-Relevant Points

- **`provisioner` is the only required field** on a StorageClass
- **Default reclaimPolicy is `Delete`** for dynamically provisioned volumes — know the difference between Delete, Retain, and Recycle
- **`WaitForFirstConsumer`** is critical for topology-aware provisioning — delays binding until Pod scheduling
- **StorageClasses are non-namespaced** (cluster-scoped resources)
- **`mountOptions` are not validated** at StorageClass creation time — errors only surface when PVs are mounted
- **`allowVolumeExpansion: true`** must be set on the StorageClass to permit PVC resizing
- Know the API group: `storage.k8s.io/v1`

