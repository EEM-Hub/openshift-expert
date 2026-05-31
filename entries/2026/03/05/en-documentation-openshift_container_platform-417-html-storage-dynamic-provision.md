---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/dynamic-provisioning
source: sources/en-documentation-openshift_container_platform-417-html-storage-dynamic-provision.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:55

## Overview
Dynamic provisioning in OpenShift Container Platform allows storage to be automatically created on demand using `StorageClass` resource objects. Cluster administrators define `StorageClass` objects that abstract the underlying storage infrastructure, enabling users to request persistent storage without needing knowledge of the backend. Multiple cloud and infrastructure provisioner plugins are supported out of the box.

## Key Concepts
- **StorageClass** is a globally scoped resource that describes and classifies storage; must be created by `cluster-admin` or `storage-admin` users
- Dynamic provisioning uses built-in provider and plugin APIs to create storage resources automatically when a PVC is submitted
- The **Cluster Storage Operator** may install a default storage class depending on the platform; this operator-owned class cannot be deleted or modified (beyond annotations/labels)
- Only **one** storage class should be the default at any time; multiple defaults trigger a `MultipleDefaultStorageClasses` alert
- A PVC that does not specify a `storageClassName` is provisioned using the default storage class
- With multiple defaults present, the **most recently created** default is used
- `volumeBindingMode: WaitForFirstConsumer` delays volume provisioning until a pod using the PVC is scheduled — strongly recommended for Azure Disk and GCE PD
- `allowVolumeExpansion: true` enables resizing of dynamically provisioned volumes
- `reclaimPolicy: Delete` means the underlying volume is deleted when the PVC is released

## Commands and Syntax

**List storage classes:**
```bash
oc get storageclass
```

**Set a storage class as default:**
```bash
oc patch storageclass <name> -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "true"}}}'
```

**Remove default from a storage class:**
```bash
oc patch storageclass <name> -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "false"}}}'
```

**Basic StorageClass definition (AWS EBS example):**
```yaml
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: <storage-class-name>
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
```

**Available provisioner plugins:**
| Platform | Provisioner |
|----------|------------|
| RHOSP Cinder | `kubernetes.io/cinder` |
| RHOSP Manila CSI | `manila.csi.openstack.org` |
| AWS EBS | `kubernetes.io/aws-ebs` |
| Azure Disk | `kubernetes.io/azure-disk` |
| Azure File | `kubernetes.io/azure-file` |
| GCE PD | `kubernetes.io/gce-pd` |
| IBM Power VS | `powervs.csi.ibm.com` |
| VMware vSphere | `csi.vsphere.vmware.com` |

## Relationships
- **PersistentVolumeClaims (PVCs)** reference StorageClasses to trigger dynamic provisioning
- **PersistentVolumes (PVs)** are the result of dynamic provisioning from a StorageClass
- **Cluster Storage Operator** manages the default platform storage class
- **CSI Driver Operators** (Manila, IBM Power VS, vSphere) automatically create required storage classes upon installation
- **RBAC** is relevant for Azure File — the `persistent-volume-binder` service account needs a ClusterRole with `get` and `create` permissions on secrets

## Exam-Relevant Points
- StorageClass objects are **globally scoped** — not namespaced
- Default storage class annotation: `storageclass.kubernetes.io/is-default-class: "true"`
- AWS EBS default type is **gp3**; available types: `io1`, `gp3`, `sc1`, `st1`
- Azure Disk: Red Hat **only supports `kind: Managed`** — `Shared` and `Dedicated` create unmanaged disks that cannot attach to OCP nodes
- Azure File does **not** support symlinks, hard links, extended attributes, sparse files, or named pipes by default; symlinks can be enabled with `mfsymlinks` mount option
- GCE PD types: `pd-standard` (default) or `pd-ssd`
- Cinder default fsType is **ext4**
- The procedure to change default storage class requires three steps: set new default → remove old default → verify
- `WaitForFirstConsumer` binding mode is strongly recommended for zone-aware provisioners (Azure Disk, GCE PD)
- For multi-cluster AWS EBS, nodes must be tagged with `kubernetes.io/cluster/<cluster_name>`

