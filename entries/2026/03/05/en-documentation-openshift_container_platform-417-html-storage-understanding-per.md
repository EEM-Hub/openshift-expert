---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/understanding-persistent-storage
source: sources/en-documentation-openshift_container_platform-417-html-storage-understanding-per.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:58

## Overview

This page covers the fundamentals of persistent storage in OpenShift Container Platform, including the lifecycle of persistent volumes (PVs) and persistent volume claims (PVCs), supported storage backends, access modes, reclaim policies, block volume support, and how to use `fsGroup` for volume security. It is the foundational reference for how stateful workloads consume storage in OpenShift.

## Key Concepts

- **Persistent Volume (PV)**: A cluster-scoped storage resource provisioned by an admin (statically) or via a `StorageClass` (dynamically). Lifecycle is independent of any pod.
- **Persistent Volume Claim (PVC)**: A project-scoped request for storage made by a developer. Binds to a matching PV.
- **Once a PV is bound to a PVC, it cannot bind to another PVC** — effectively scoping the PV to the binding project's namespace.
- **Provisioning**: Static (admin pre-creates PVs) or dynamic (provisioner creates PV in response to PVC).
- **Binding**: Control loop watches for new PVCs and binds to the smallest PV matching access mode and size. Claims remain unbound indefinitely if no match exists.
- **Storage Object in Use Protection**: Enabled by default. Prevents deletion of PVCs in active use by pods and PVs bound to PVCs — deletion is postponed until no longer in use.
- **Reclaim policies**:
  - `Retain` — PV and data preserved after PVC deletion; manual cleanup required.
  - `Recycle` — **Deprecated in OCP 4**; dynamic provisioning recommended instead.
  - `Delete` — Deletes PV object AND the backing storage asset (e.g., EBS volume).
  - Dynamically provisioned volumes always use `Delete`.
- **PV phases**: Available → Bound → Released → Failed.
- **Access modes**:
  - `ReadWriteOnce` (RWO) — single node read-write
  - `ReadWriteOncePod` (RWOP) — single pod on single node (uses SELinux mount)
  - `ReadOnlyMany` (ROX) — many nodes read-only
  - `ReadWriteMany` (RWX) — many nodes read-write
- Access modes describe **capabilities, not enforced constraints** — invalid use produces runtime mount errors.
- **Block volumes**: Raw block (no filesystem) via `volumeMode: Block`. Pods must allow privileged containers. Use `volumeDevices` and `devicePath` instead of `volumeMounts`/`mountPath`.
- **fsGroup**: When specified in `securityContext`, Kubernetes changes ownership of volume files to the specified GID and sets the `setgid` bit on directories. Applies only to certain volume types.

## Commands and Syntax

```bash
# List persistent volumes
oc get pv

# Delete a persistent volume
oc delete pv <pv_name>

# Change reclaim policy to Retain
oc patch pv <pv_name> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

**PV definition:**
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
  mountOptions:
    - nfsvers=4.1
  nfs:
    path: /tmp
    server: 172.17.0.2
```

**PVC definition:**
```yaml
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: myclaim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 8Gi
  storageClassName: gold
```

**Block volume pod spec (uses `volumeDevices` instead of `volumeMounts`):**
```yaml
spec:
  containers:
    - volumeDevices:
        - name: data
          devicePath: /dev/xvda
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: block-pvc
```

## Relationships

- **StorageClass** — PVCs reference a StorageClass to trigger dynamic provisioning; ties into CSI drivers.
- **CSI Drivers** — Most cloud storage (EBS, Azure Disk, vSphere, GCP PD) consumed via Container Storage Interface drivers.
- **Pods** — Consume PVCs via `volumes` block with `persistentVolumeClaim` source.
- **Security Context Constraints (SCCs)** — `fsGroup` strategy in SCCs controls which GIDs pods can use; determines whether `fsGroup` in pod spec is honored.
- **Red Hat OpenShift Data Foundation (ODF)** — Provides RWX-capable, enterprise-grade storage.
- **Node scheduling** — RWO volumes tie pods to specific nodes; node failures can cause multi-attach errors.

## Exam-Relevant Points

- **PVs are cluster-scoped; PVCs are project/namespace-scoped.** A bound PV is effectively scoped to the PVC's namespace.
- **Recycle is deprecated in OCP 4** — use dynamic provisioning instead.
- **Dynamically provisioned volumes always have `Delete` reclaim policy.**
- **Binding matches on access modes and size only**, picking the smallest sufficient PV.
- **Storage Object in Use Protection** is enabled by default and prevents data loss from premature PV/PVC deletion.
- **Access modes are capabilities, not enforced constraints** — provider is responsible for runtime errors.
- **RWO volumes cannot be mounted on multiple nodes simultaneously.** If a node fails, force-delete the pod to allow reattachment.
- **Block volumes** require `volumeMode: Block` on both PV and PVC, `volumeDevices`/`devicePath` in pod spec, and privileged containers.
- **Fibre Channel and HostPath do not support mount options.**
- **NFS supports all access modes** (RWO, ROX, RWX). AWS EBS and Azure Disk only support RWO/RWOP.
- **vSphere RWX** requires vSAN file service to be configured.
- **fsGroup** changes volume file ownership and sets setgid on directories; only affects supported volume types.
- Know the PV lifecycle phases: **Available → Bound → Released → Failed**.
- **Manual PV reclamation** steps: delete PV, clean data on storage asset, optionally delete or reuse the storage asset.
- **`oc patch pv`** is the command to change reclaim policy on an existing PV.

