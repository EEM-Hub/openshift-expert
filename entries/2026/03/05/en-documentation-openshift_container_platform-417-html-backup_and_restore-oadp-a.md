---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/backup_and_restore/oadp-application-backup-and-restore
source: sources/en-documentation-openshift_container_platform-417-html-backup_and_restore-oadp-a.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:31

## Overview
This page covers the OpenShift API for Data Protection (OADP), Red Hat's solution for backing up and restoring customer applications on OpenShift Container Platform. OADP protects applications, cluster resources, persistent volumes, internal images, and virtual machines. It is built on top of Velero and supports multiple backup strategies including CSI snapshots, file system backups, and the Data Mover feature.

## Key Concepts
- **OADP** safeguards customer workloads but is **not** a disaster recovery solution for etcd or OpenShift Operators
- **Full cluster backup and restore are not supported** — only workload namespaces and cluster-scoped resources
- OADP provides five core APIs: **Backup**, **Restore**, **Schedule**, **BackupStorageLocation**, **VolumeSnapshotLocation**
- **Data Mover** enables moving snapshots to remote object storage (uses Kopia under the hood)
- **Velero** is the upstream project; OADP 1.4 uses Velero 1.14
- **Kopia** is used for file system backup and data mover operations; supports configurable hash, encryption, and splitter algorithms
- **VolumePolicy** feature allows backing up different volumes in the same namespace with `skip`, `snapshot`, or `fs-backup` actions
- **CSI snapshots** are the preferred PV backup method; the CSI plugin is now built into Velero (no init container needed as of OADP 1.4)
- **BackupStorageLocation (BSL)** defines where backup data is stored (S3-compatible, Azure, GCP)
- **DataProtectionApplication (DPA)** is the primary CR for configuring OADP
- OADP installs in the `openshift-adp` namespace by default
- `must-gather` tool collects OADP diagnostic data and generates a Markdown summary (as of 1.4.5)

## Commands and Syntax

**Save DPA configuration before upgrade:**
```bash
oc get dpa -n openshift-adp -o yaml > dpa.orig.backup
```

**Two-step restore workaround (for Deployments referencing ImageStreams):**
```bash
# Step 1: Restore excluding Deployments
velero restore create <RESTORE_NAME> \
  --from-backup <BACKUP_NAME> \
  --exclude-resources=deployment.apps

# Step 2: Restore only Deployments
velero restore create <RESTORE_NAME> \
  --from-backup <BACKUP_NAME> \
  --include-resources=deployment.apps
```

**Verify OADP upgrade:**
```bash
oc get dpa -n openshift-adp -o yaml
```

**DPA fields for tuning:**
- `spec.configuration.velero.client-qps` (default: 100)
- `spec.configuration.velero.client-burst` (default: 100)
- `spec.containerImagePullPolicy` — overrides image pull policy
- `spec.backupLocations[].velero.config.checksumAlgorithm` — checksum config for BSL

## Relationships
- **etcd backup** is separate from OADP — etcd uses its own backup/restore mechanism
- **Velero** is the upstream engine; OADP wraps it with OpenShift integration
- **CSI drivers** are required for CSI snapshot-based backups
- **Kopia** handles file system backup and data mover repository operations
- **OpenShift Virtualization (KubeVirt)** — OADP can back up VMs via the `kubevirt` Velero plugin (v0.7.1 in OADP 1.4.3)
- **OLM (Operator Lifecycle Manager)** manages OADP Operator installation and upgrades via subscription channels
- **ImageStreams** can cause restore issues with Deployments due to trigger-based pod rollouts

## Exam-Relevant Points
- OADP does **not** back up etcd or Operators — these require separate procedures
- Full cluster backup/restore is **not supported**
- OADP version support matrix: **OADP 1.4** supports OCP 4.14–4.17; **OADP 1.3** supports OCP 4.12–4.15
- Upgrades must be sequential — **never skip minor versions** (1.1→1.2→1.3→1.4)
- Default namespace is `openshift-adp`
- OADP 1.4 changed default `checksumAlgorithm` from `""` to `CRC32` in upstream, but DPA-created BSLs default to `""` for backward compatibility
- Velero client QPS/burst defaults changed from 30/20 to 100/100 in OADP 1.4
- CSI plugin no longer requires a separate init container in OADP 1.4
- When using Noobaa (MCG) as backup location, `checksumAlgorithm` must be explicitly set or left empty
- Known issue: Cassandra pods may enter `CrashLoopBackoff` after restore — fix by deleting affected StatefulSet pods
- `resourceTimeout` Velero argument can resolve `context deadline exceeded` errors during large-scale restores
- DPA namespace names longer than 37 characters previously caused labeling failures (fixed in 1.4.1)
- `must-gather` data must be attached to all customer support cases

