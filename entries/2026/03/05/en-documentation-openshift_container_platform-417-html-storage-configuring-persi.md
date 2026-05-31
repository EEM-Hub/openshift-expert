---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/configuring-persistent-storage
source: sources/en-documentation-openshift_container_platform-417-html-storage-configuring-persi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:54

## Overview

This page covers configuring persistent storage in OpenShift Container Platform 4.17 across multiple cloud and infrastructure providers: AWS EBS, Azure Disk, Azure File, GCE Persistent Disk, VMware vSphere, and local volumes. It explains how to create storage classes, persistent volumes (PVs), persistent volume claims (PVCs), and how volumes are formatted and attached. A key theme is the migration from in-tree volume plugins to CSI drivers.

## Key Concepts

- **Persistent Volumes (PVs)** are cluster-scoped storage resources not bound to a single project/namespace; they can be shared across the cluster.
- **Persistent Volume Claims (PVCs)** are namespace-scoped requests for storage by users — they abstract away infrastructure details.
- **Storage Classes** differentiate storage tiers and enable dynamic provisioning of PVs.
- **CSI automatic migration** from in-tree volume plugins to CSI drivers is available:
  - AWS EBS: OCP 4.12+
  - Azure Disk: OCP 4.11+
  - Azure File: OCP 4.13+
  - GCE PD: OCP 4.14+
  - vSphere: OCP 4.14+
- **Volume formatting**: OCP checks `fsType` before mounting; unformatted volumes are automatically formatted (erasing existing data).
- **High availability** of storage is the responsibility of the underlying storage provider, not OCP.
- **Default EBS storage** for OCP 4.10+ is **gp3** using the AWS EBS CSI driver.
- **Maximum EBS volumes per node**: 39 (counted separately for in-tree and CSI).
- **Azure Disk**: Only `kind: Managed` is supported by Red Hat. `Shared` and `Dedicated` create unmanaged disks that cannot attach to OCP nodes.
- **Azure Ultra Disks**: High-performance storage requiring `ultraSSDCapability: Enabled` on the MachineSet and a specific storage class with `skuname: UltraSSD_LRS`.
- **Azure File** uses SMB (Server Message Block) protocol and requires a Secret with storage account credentials.
- **Azure File** supports `ReadWriteMany` (RWX) access mode — unlike most block storage providers.
- **GCE Persistent Disk** supports a max of 128 PDs per node (127 usable, 1 for root).
- **vSphere volumes** require a `vmdk` disk on a VMFS or vSAN datastore; supports `Filesystem` and `Block` volume modes.
- **vSphere static provisioning**: Admin creates VMDK, then PV, then user creates PVC.
- **Local volumes** are local disks/partitions/directories on a node — not replicated and subject to node availability.
- **Local Volume Operator** manages local storage via `LocalVolume` CRs; available from OperatorHub.
- **Local volumes** do NOT support dynamic provisioning.
- **Reclaim policies**: `Retain` (keep data after PVC deletion) vs `Delete` (remove data).
- **`volumeBindingMode: WaitForFirstConsumer`** delays PV binding until a pod using the PVC is scheduled — important for topology-aware storage.

## Commands and Syntax

**Create an encrypted EBS StorageClass with KMS:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: <storage-class-name>
parameters:
  fsType: ext4
  encrypted: "true"
  kmsKeyId: <ARN-of-KMS-key>
provisioner: ebs.csi.aws.com
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

**Azure Ultra Disk StorageClass:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ultra-disk-sc
parameters:
  cachingMode: None
  diskIopsReadWrite: "2000"
  diskMbpsReadWrite: "320"
  kind: managed
  skuname: UltraSSD_LRS
provisioner: disk.csi.azure.com
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

**Enable ultra disks on MachineSet:**
```yaml
spec:
  template:
    spec:
      metadata:
        labels:
          disk: ultrassd
      providerSpec:
        value:
          ultraSSDCapability: Enabled
```

**Azure File Secret:**
```bash
oc create secret generic <secret-name> \
  --from-literal=azurestorageaccountname=<account> \
  --from-literal=azurestorageaccountkey=<key>
```

**vSphere static PV:**
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv0001
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  vsphereVolume:
    volumePath: "[datastore1] volumes/myDisk"
    fsType: ext4
```

**Create VMDK for vSphere:**
```bash
vmkfstools -c 2G /vmfs/volumes/datastore1/volumes/myDisk.vmdk
```

**Local Volume Operator — LocalVolume CR:**
```yaml
apiVersion: local.storage.openshift.io/v1
kind: LocalVolume
metadata:
  name: local-disks
  namespace: openshift-local-storage
spec:
  nodeSelector:
    nodeSelectorTerms:
      - matchExpressions:
          - key: kubernetes.io/hostname
            operator: In
            values:
              - ip-10-0-136-143
  storageClassDevices:
    - storageClassName: local-sc
      volumeMode: Filesystem
      fsType: ext4
      devicePaths:
        - /dev/xvde
```

**Useful verification commands:**
```bash
oc get pv                    # List persistent volumes
oc get pvc                   # List persistent volume claims
oc get machines              # Verify machine state
oc debug node/<name> -- chroot /host lsblk   # Check block devices on node
oc get all -n openshift-local-storage        # Check local storage operator
```

## Relationships

- **CSI Drivers** — Each cloud provider section references its CSI driver (AWS EBS CSI, Azure Disk CSI, Azure File CSI, GCE PD CSI, vSphere CSI). CSI enables advanced features like volume snapshots.
- **Machine Management** — Azure ultra disks require MachineSet configuration; relates to machine management and node provisioning.
- **Storage Operator** — Local volumes are managed by the Local Volume Operator (installed from OperatorHub).
- **Security** — AWS KMS encryption for EBS volumes; Azure File requires Secrets for credentials.
- **Scheduling** — `WaitForFirstConsumer` binding mode ties into pod scheduling and node topology.
- **StatefulSets** — Local volumes are commonly used with StatefulSets for workloads needing consistent local storage.

## Exam-Relevant Points

- **Default EBS type for OCP 4.10+** is **gp3** (not gp2).
- **Max EBS volumes per node**: **39** (in-tree and CSI counted separately).
- **CSI migration versions**: AWS EBS (4.12), Azure Disk (4.11), Azure File (4.13), GCE PD (4.14), vSphere (4.14).
- Azure Disk only supports **`kind: Managed`** — `Shared` and `Dedicated` are NOT supported.
- Azure Ultra Disk minimum PVC size is **4Gi**.
- Azure File uses **SMB** protocol.
- Azure File supports **ReadWriteMany (RWX)** access mode.
- GCE PD max per node: **128** (127 usable).
- vSphere VMDK must exist on datastore BEFORE creating the PV (static provisioning).
- **Local volumes do NOT support dynamic provisioning**.
- Local Volume Operator is installed in the **`openshift-local-storage`** namespace.
- `volumeBindingMode: WaitForFirstConsumer` defers PV binding until pod scheduling.
- Unformatted volumes are **automatically formatted** (all existing data erased) based on `fsType`.
- PVs are **cluster-scoped**; PVCs are **namespace-scoped**.
- High availability is the **storage provider's responsibility**, not OCP's.
- The `reclaimPolicy` on a StorageClass determines what happens to the PV when PVC is deleted (`Delete` vs `Retain`).

