---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.10/html-single/storage/index
source: sources/en-documentation-openshift_container_platform-410-html-single-storage-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:13

## Overview
This page provides a comprehensive overview of storage in OpenShift Container Platform 4.10, covering ephemeral and persistent storage concepts, the PV/PVC lifecycle, access modes, reclaim policies, volume types, and the Container Storage Interface (CSI). It serves as the foundational reference for configuring and managing storage in an OCP cluster.

## Key Concepts

- **Two storage categories**: Ephemeral storage (transient, pod-scoped) and Persistent storage (survives pod lifecycle)
- **Persistent Volume (PV)**: Cluster-scoped resource representing a piece of storage, provisioned statically by an admin or dynamically via StorageClass
- **Persistent Volume Claim (PVC)**: Project-scoped request for storage by a developer; once bound to a PV, that PV is scoped to the binding project's namespace
- **PVs are not namespace-scoped** — they can be shared across the cluster, but once bound to a PVC they are effectively scoped to that PVC's namespace
- **Access Modes**: ReadWriteOnce (RWO), ReadOnlyMany (ROX), ReadWriteMany (RWX), ReadWriteOncePod (RWOP)
- **Reclaim Policies**: `Retain` (manual cleanup), `Recycle` (deprecated in OCP 4), `Delete` (removes PV and external storage asset)
- **Dynamically provisioned volumes are always deleted** when released
- **Storage Object in Use Protection**: Prevents deletion of PVCs actively used by pods and PVs bound to PVCs (enabled by default)
- **Ephemeral storage** uses two partitions: **root** (`/var/lib/kubelet/`, `/var/log/`) and optional **runtime** (overlay filesystems, image layers)
- **Ephemeral storage provides no IOPS or throughput SLAs**
- **Container Storage Interface (CSI)**: Vendor-neutral API for managing container storage across orchestration systems
- **Dynamic Provisioning**: Creates storage volumes on-demand, eliminating need for admin pre-provisioning
- **OpenShift Data Foundation**: Provides agnostic persistent storage supporting file, block, and object storage

## Commands and Syntax

**Monitor ephemeral storage:**
```bash
df -h /var/lib
```

**PV definition example:**
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv0001
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
```

**Delete a PV (manual reclaim):**
```bash
oc delete pv <pv-name>
```

**Change reclaim policy:**
```bash
oc patch pv <pv-name> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

**List persistent volumes:**
```bash
oc get pv
```

## Relationships

- **StorageClass** → enables Dynamic Provisioning → creates PVs automatically when PVCs are submitted
- **PVC** → binds to → **PV** → backed by storage plugin (NFS, EBS, Cinder, vSphere, etc.)
- **CSI** is the modern interface replacing in-tree volume plugins and FlexVolume
- **OpenShift Data Foundation** provides the managed storage layer on top of these primitives
- **Ephemeral storage** relates to node resource management, pod eviction, and resource quotas
- **RBAC** controls who can provision and consume storage resources
- **StatefulSets** depend on persistent storage for stateful application deployments

## Exam-Relevant Points

- **Recycle reclaim policy is deprecated in OCP 4** — dynamic provisioning is the recommended replacement
- **Dynamically provisioned volumes always use the Delete reclaim policy**
- **PVs are cluster-scoped; PVCs are project/namespace-scoped**
- **A PV bound to a PVC cannot be bound to additional PVCs** — effectively one-to-one binding
- **Storage Object in Use Protection is enabled by default** — prevents data loss from premature deletion
- **Claims remain unbound indefinitely** if no matching PV exists (they do not fail — they wait)
- **OCP binds PVCs to the smallest PV that matches** all criteria to minimize waste
- **Four access modes**: RWO, ROX, RWX, RWOP — know which storage backends support which modes
- **Supported PV plugins**: AWS EBS, AWS EFS, Azure Disk, Azure File, Cinder, Fibre Channel, GCE PD, HostPath, iSCSI, Local volume, NFS, OpenStack Manila, ODF, VMware vSphere, AliCloud Disk, IBM VPC Block
- **Manual PV reclaim procedure**: delete PV → clean up data on storage asset → delete or reuse storage asset → create new PV
- **`oc patch pv`** is the command to change reclaim policy on an existing PV
- **Ephemeral storage** can cause pod eviction if local storage fills up; pods cannot request guaranteed local storage

