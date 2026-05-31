---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/persistent-storage-using-local-storage
source: sources/en-documentation-openshift_container_platform-417-html-storage-persistent-storag.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:56

## Overview

OpenShift Container Platform provides three solutions for provisioning node-local persistent storage: HostPath Provisioner (HPP), Local Storage Operator (LSO), and Logical Volume Manager (LVM) Storage. Each offers different capabilities for mapping local disks and filesystems to Persistent Volumes, with LVM Storage being the most feature-rich (dynamic provisioning, snapshots, PVC expansion) while LSO and HPP offer simpler static provisioning models. All three are limited to node-local storage with ReadWriteOnce access mode only.

## Key Concepts

- **Local storage is node-bound** — if the node becomes unavailable, the workload using its local storage also becomes unavailable. Data replication must be handled separately.
- **Three provisioning solutions:**
  - **HPP (HostPath Provisioner):** Maps host filesystem paths to storage classes. Available in upstream Kubernetes but Red Hat does not recommend the upstream version. No block storage support.
  - **LSO (Local Storage Operator):** Assigns raw disks/partitions to storage classes via `LocalVolume` CR. Developed by Red Hat. Static provisioning only.
  - **LVM Storage:** Configures disks as lvm2 volume groups exposed as storage classes. Uses TopoLVM CSI driver for dynamic provisioning. Most capable option.
- **Local volumes can only be statically created PVs** (when using LSO). LVM Storage is the only solution supporting dynamic provisioning.
- **Volume modes:** `Filesystem` (formatted with ext4 or xfs) or `Block` (raw, unformatted).
- **All three solutions support RWO only** — no RWX. RWO allows access from multiple pods on the same node.
- **None support object storage** — use an S3 solution like MultiClusterGateway from ODF instead.
- **Isolation boundary:** LVM Storage and LSO use LVM Logical Volumes (higher isolation); HPP uses filesystem paths (lower isolation).
- **`forceWipeDevicesAndDestroyAllData`** calls `wipefs` to remove partition table signatures, useful for disk reuse (e.g., SNO redeployments, ODF OSD reuse). Default is `false`.
- **RHEL KVM requirement:** VMs must have serial numbers assigned to disks (`virsh edit` with `<serial>`) or disks won't be identifiable after reboot.

## Commands and Syntax

**Install LSO:**
```bash
# Create the namespace
oc adm new-project openshift-local-storage

# Optional: clear default node selector (for infra nodes)
oc annotate namespace openshift-local-storage openshift.io/node-selector=''

# Optional: allow management CPU pool (SNO with workload partitioning)
oc annotate namespace openshift-local-storage workload.openshift.io/allowed='management'

# Apply operator group + subscription
oc apply -f openshift-local-storage.yaml

# Verify
oc -n openshift-local-storage get pods
oc get csvs -n openshift-local-storage
```

**Operator subscription YAML:**
```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: local-operator-group
  namespace: openshift-local-storage
spec:
  targetNamespaces:
    - openshift-local-storage
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: local-storage-operator
  namespace: openshift-local-storage
spec:
  channel: stable
  installPlanApproval: Automatic
  name: local-storage-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

**LocalVolume CR (Filesystem example):**
```yaml
apiVersion: "local.storage.openshift.io/v1"
kind: "LocalVolume"
metadata:
  name: "local-disks"
  namespace: "openshift-local-storage"
spec:
  nodeSelector:
    nodeSelectorTerms:
    - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - ip-10-0-140-183
  storageClassDevices:
    - storageClassName: "local-sc"
      forceWipeDevicesAndDestroyAllData: false
      volumeMode: Filesystem
      fsType: xfs
      devicePaths:
        - /dev/disk/by-id/wwn-0x...
```

**Verify provisioning:**
```bash
oc get all -n openshift-local-storage
oc get pv
```

## Relationships

- **OLM / OperatorHub:** LSO is installed via Operator Lifecycle Manager using a Subscription CR
- **PV/PVC/StorageClass:** LSO auto-creates StorageClasses and statically provisions PVs; workloads consume via PVCs
- **OpenShift Data Foundation (ODF):** Local storage solutions can serve as underlying providers for ODF's S3 object storage
- **TopoLVM CSI driver:** Used by LVM Storage for dynamic provisioning and topology awareness
- **SNO (Single-Node OpenShift):** Relevant for workload partitioning annotations and disk reuse scenarios
- **DaemonSets:** LSO deploys `diskmaker-manager` as a DaemonSet to manage disks on selected nodes

## Exam-Relevant Points

- **LVM Storage is the only local storage solution supporting dynamic provisioning, PVC expansion, volume snapshots, and volume clones**
- **LSO requires the `LocalVolume` CR** — it does NOT support dynamic provisioning
- **LSO installs into the `openshift-local-storage` namespace** — this is the required namespace
- **Do not use different storage class names for the same device** — doing so creates multiple PVs
- **Editing a `LocalVolume` object does not change `fsType` or `volumeMode` of existing PVs** (destructive operation risk)
- **Device paths should use `/dev/disk/by-id/`** for stable identification
- **All three solutions only support RWO access mode** — none support RWX
- **Supported filesystems for LSO and LVM Storage:** ext4 and xfs
- **HPP does not support block storage**; LSO and LVM Storage do
- **LVM Storage supports automatic disk discovery at both install and runtime**; LSO has it as Technology Preview at install only

