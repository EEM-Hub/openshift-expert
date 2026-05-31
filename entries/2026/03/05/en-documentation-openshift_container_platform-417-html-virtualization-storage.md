---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/storage
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-storage.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:21

## Overview
This chapter covers storage configuration for OpenShift Virtualization (OpenShift CNV), including storage profiles, Containerized Data Importer (CDI) configuration, data volumes, automatic boot source updates, and local storage via the hostpath provisioner. It details both mandatory and optional storage tasks needed to run virtual machines on OpenShift.

## Key Concepts

- **Storage Profile**: Automatically created per storage class; provides recommended storage settings (accessModes, volumeMode, cloneStrategy). Must be manually configured if CDI does not recognize the storage provider.
- **Containerized Data Importer (CDI)**: Manages importing, uploading, and cloning VM disk images. Requires scratch space (temporary PVC equal to destination DV size) for some operations.
- **DataVolume (DV)**: Abstraction that automates PVC creation and data population for VM disks. Supports preallocation for write performance.
- **Boot Sources**: Pre-imported OS images ready to clone for new VMs. CDI automatically updates Red Hat boot sources by default via `DataImportCron` objects.
- **virt-default storage class**: Takes precedence over the cluster default storage class for virtualization workloads. Annotated with `storageclass.kubevirt.io/is-default-virt-class: "true"`.
- **Cloning strategies**: `snapshot` (default when snapshots available), `copy` (host-assisted, least efficient), `csi-clone` (CSI clone API, must be explicitly set).
- **File system overhead**: 5.5% of filesystem PVC reserved by default; configurable.
- **Hostpath Provisioner (HPP)**: For local storage; HPP Operator auto-installed with OpenShift Virtualization Operator.
- **With ODF (OpenShift Data Foundation)**: Use RBD block mode PVCs (`ocs-storagecluster-ceph-rbd` storage class, `VolumeMode: Block`) for best performance.
- **VolumeSnapshotClass**: If a storage class has multiple VolumeSnapshotClasses, you must specify one via `spec.snapshotClass` in the StorageProfile or set a default with annotation `snapshot.storage.kubernetes.io/is-default-class: "true"`.
- **`dataImportCronSourceFormat`**: Indicates whether golden images are stored as PVCs or volume snapshots.
- **`enableCommonBootImageImport` feature gate**: Controls automatic updates for all system-defined (Red Hat) boot sources. Disabling deletes all `DataImportCron` objects but not previously imported images.

## Commands and Syntax

```bash
# View storage profiles
oc get storageprofile
oc describe storageprofile <name>

# Edit a storage profile
oc edit storageprofile <storage_class>

# Disable automatic Red Hat boot source updates
oc patch hyperconverged kubevirt-hyperconverged -n openshift-cnv \
  --type json -p '[{"op": "replace", "path": \
  "/spec/featureGates/enableCommonBootImageImport", "value": false}]'

# Re-enable automatic boot source updates
oc patch hyperconverged kubevirt-hyperconverged -n openshift-cnv \
  --type json -p '[{"op": "replace", "path": \
  "/spec/featureGates/enableCommonBootImageImport", "value": true}]'

# Set virt-default storage class
oc patch storageclass <name> -p '{"metadata": {"annotations": {"storageclass.kubevirt.io/is-default-virt-class": "true"}}}'

# Set cluster default storage class
oc patch storageclass <name> -p '{"metadata": {"annotations": {"storageclass.kubernetes.io/is-default-class": "true"}}}'

# Find current virt-default storage classes
oc get sc -o json | jq '.items[].metadata|select(.annotations."storageclass.kubevirt.io/is-default-virt-class"=="true")|.name'

# Set default VolumeSnapshotClass
oc patch VolumeSnapshotClass <name> --type=merge \
  -p '{"metadata":{"annotations":{"snapshot.storage.kubernetes.io/is-default-class":"true"}}}'

# Delete outdated boot source objects
oc delete DataVolume,VolumeSnapshot -n openshift-virtualization-os-images \
  --selector=cdi.kubevirt.io/dataImportCron

# Check expected source format for boot images
oc get storageprofile <storage_class> -o json | jq .status.dataImportCronSourceFormat
```

**StorageProfile YAML example:**
```yaml
apiVersion: cdi.kubevirt.io/v1beta1
kind: StorageProfile
metadata:
  name: <provisioner_class>
spec:
  claimPropertySets:
  - accessModes:
    - ReadWriteOnce
    volumeMode: Filesystem
  cloneStrategy: csi-clone
  snapshotClass: <snapshot_class_name>
```

## Relationships

- **Storage Classes → Storage Profiles**: One StorageProfile is automatically created per StorageClass.
- **CDI → DataVolumes/PVCs**: CDI manages the lifecycle of importing data into DataVolumes and their backing PVCs.
- **DataImportCron → Boot Sources**: DataImportCron objects poll and update boot source images; controlled by `enableCommonBootImageImport` feature gate for Red Hat sources.
- **HyperConverged CR**: Central configuration point for feature gates, custom boot source templates (`dataImportCronTemplates`), and storage class overrides.
- **OpenShift Data Foundation (ODF)**: Recommended backend; use `ocs-storagecluster-ceph-rbd` with Block volumeMode.
- **HPP Operator**: Installed alongside OpenShift Virtualization Operator for local storage scenarios.
- **RBAC**: Required to enable cross-namespace DataVolume cloning.

## Exam-Relevant Points

- **Mandatory tasks**: Configure a default storage class and configure storage profiles for unrecognized providers. Without a default storage class, DVs/PVCs stay in `Pending` and boot source images cannot be auto-imported.
- **Default file system overhead is 5.5%** of PVC space.
- **Three cloning strategies**: `snapshot` (default), `copy` (least efficient), `csi-clone` (must be explicitly configured).
- **virt-default storage class overrides the cluster default** for virtualization workloads. Only one should be set at a time.
- **`enableCommonBootImageImport`** feature gate controls Red Hat boot source auto-updates; custom boot sources are NOT affected by this gate.
- **ODF best practice**: Use RBD block mode (`ocs-storagecluster-ceph-rbd`, `VolumeMode: Block`) — more efficient than CephFS or RBD filesystem mode.
- **Empty `status` section** in a StorageProfile means CDI does not recognize the provisioner — manual configuration required.
- **CDI scratch space**: Temporary PVC provisioned equal to the destination DV size during import/upload operations.
- **Boot source images stored in** `openshift-virtualization-os-images` namespace.
- **Storage class annotations**: `storageclass.kubernetes.io/is-default-class` (cluster default) vs `storageclass.kubevirt.io/is-default-virt-class` (virt default).
- **Cannot modify storage class parameters in-place** — must delete and recreate, then reapply StorageProfile customizations.

