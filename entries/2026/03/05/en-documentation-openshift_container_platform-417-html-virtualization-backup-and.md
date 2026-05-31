---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/backup-and-restore
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-backup-and.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:15

## Overview

This page covers backup and restore strategies for virtual machines (VMs) in OpenShift Virtualization, focusing on two primary methods: VM snapshots (using CSI volume snapshots) and the OpenShift API for Data Protection (OADP). It details snapshot lifecycle operations (create, restore, delete), application-consistent snapshots via QEMU guest agent, and OADP integration with Velero for enterprise backup workflows.

## Key Concepts

- **VM Snapshot**: Captures the state and data of a VM at a specific point in time; includes copies of all CSI volumes and VM spec/metadata. Snapshots are immutable after creation.
- **QEMU Guest Agent**: Freezes/thaws the VM filesystem before/after snapshot to ensure consistency. Included in default Red Hat templates. Without it, only best-effort snapshots are possible.
- **Application-consistent snapshots**: On Linux, QEMU GA freeze hooks quiesce applications and filesystems. On Windows, the Volume Shadow Copy Service (VSS) handles the same cycle.
- **Online vs. Offline snapshots**: Snapshots can be taken on running (online) or stopped (offline) VMs. Online snapshots have a default 5-minute timeout (`FailureDeadline`).
- **Hot-plugged disks**: Online snapshots support hot-plugged disks, but hot-plugged disks not in the VM spec are excluded from the snapshot.
- **Three CRDs** for snapshot management:
  - `VirtualMachineSnapshot` — user request to create a snapshot
  - `VirtualMachineSnapshotContent` — the provisioned snapshot resource (1:1 binding with VirtualMachineSnapshot)
  - `VirtualMachineRestore` — user request to restore a VM from a snapshot
- **Snapshot indications**: `Online`, `GuestAgent`, `NoGuestAgent` — metadata about conditions during snapshot creation
- **OADP (OpenShift API for Data Protection)**: Uses Velero under the hood. Requires OADP 1.3.x+ with OpenShift Virtualization 4.14+. Supports CSI backups and CSI backups with DataMover only (not file system backup or volume snapshot backup/restore).
- **Cloning from snapshot**: You can create a new VM from a snapshot, but VMs with vTPM devices cannot be cloned or created from snapshots.
- **Storage requirements**: Disks must be PVCs or DataVolumes, belong to a CSI-capable storage class, and be bound/populated.
- **Supported storage providers**: Red Hat OpenShift Data Foundation, or any CSI driver supporting Kubernetes Volume Snapshot API.

## Commands and Syntax

**Check Snapshot feature gate:**
```bash
oc get kubevirt kubevirt-hyperconverged -n openshift-cnv -o yaml
# Look for: spec.developerConfiguration.featureGates: [Snapshot]
```

**Create a snapshot (CLI):**
```yaml
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineSnapshot
metadata:
  name: <snapshot_name>
spec:
  source:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: <vm_name>
```
```bash
oc create -f <snapshot_name>.yaml
oc wait <vm_name> <snapshot_name> --for condition=Ready
oc describe vmsnapshot <snapshot_name>
```

**Restore a VM from snapshot (CLI):**
```yaml
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineRestore
metadata:
  name: <vm_restore>
spec:
  target:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: <vm_name>
  virtualMachineSnapshotName: <snapshot_name>
```
```bash
oc create -f <vm_restore>.yaml
oc get vmrestore <vm_restore>   # verify status.complete: true
```

**targetReadinessPolicy options** (for restore when VM is not stopped):
- `FailImmediate` — fail if VM not ready
- `StopTarget` — stop the VM, then restore
- `WaitGracePeriod 5` — wait up to N minutes (default)
- `WaitEventually` — wait indefinitely

**Delete a snapshot:**
```bash
oc delete vmsnapshot <snapshot_name>
oc get vmsnapshot   # verify deletion
```

## Relationships

- **CSI Volume Snapshots**: VM snapshots depend on the underlying Kubernetes CSI volume snapshot capability
- **OpenShift Data Foundation (ODF)**: Primary supported storage backend for snapshots
- **OADP / Velero**: Enterprise backup solution that integrates with OpenShift Virtualization for scheduled and policy-based backups; uses CSI snapshots under the hood
- **QEMU Guest Agent**: Ties into the freeze/thaw mechanism also used by Velero backup plugins
- **DataVolumes and PVCs**: Snapshots capture these storage resources; DataVolumes are CDI-managed PVCs
- **Operator Lifecycle Manager**: OADP Operator installation, including disconnected/restricted network scenarios

## Exam-Relevant Points

- The three snapshot CRDs: `VirtualMachineSnapshot`, `VirtualMachineSnapshotContent`, `VirtualMachineRestore` — know their purposes and 1:1 binding relationship
- QEMU guest agent is required for consistent (quiesced) online snapshots; without it, a best-effort snapshot is taken
- Online snapshots default to a **5-minute failure deadline**; configurable via `FailureDeadline` in the snapshot spec
- Snapshot feature gate (`Snapshot`) must be enabled in the `kubevirt` CR under `spec.developerConfiguration.featureGates`
- OADP 1.3.x+ is required for OpenShift Virtualization 4.14+; earlier OADP versions are unsupported
- OADP supports only **CSI backups** and **CSI backups with DataMover** — file system backup and volume snapshot backup/restore are excluded
- Disks must be PVCs or DataVolumes bound to a PV and belonging to a CSI-capable storage class to be included in snapshots
- VMs with **vTPM** cannot be cloned from snapshots
- Snapshot indications (`Online`, `GuestAgent`, `NoGuestAgent`) provide diagnostic info about snapshot conditions
- Restoring from CLI requires the VM to be powered off (or use `targetReadinessPolicy` to control behavior)
- The API group for snapshots is `snapshot.kubevirt.io/v1beta1`

