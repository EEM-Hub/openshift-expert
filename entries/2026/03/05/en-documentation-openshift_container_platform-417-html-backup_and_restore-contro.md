---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/backup_and_restore/control-plane-backup-and-restore
source: sources/en-documentation-openshift_container_platform-417-html-backup_and_restore-contro.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:30

## Overview
This page covers the procedures for backing up and restoring the etcd key-value store in OpenShift Container Platform 4.17. etcd persists the state of all resource objects in the cluster. The page details manual backup procedures, automated backup (Technology Preview), and disaster recovery scenarios including restoring to a previous cluster state and recovering from expired control plane certificates.

## Key Concepts
- **etcd** is the key-value store that persists the state of all OpenShift resource objects
- Backups should be stored in a secure location **outside** the OCP environment
- **Do not** take an etcd backup before the first certificate rotation (24 hours after install) — backup will contain expired certificates
- Take backups during **non-peak hours** due to high I/O cost of etcd snapshots
- **Only back up from a single control plane host** — do not take backups from each control plane host
- Backup must match the **same z-stream release** for restore (e.g., 4.17.5 backup for 4.17.5 cluster)
- Backup produces two files:
  - `snapshot_<datetimestamp>.db` — the etcd snapshot
  - `static_kuberesources_<datetimestamp>.tar.gz` — static pod resources (and encryption keys if etcd encryption is enabled)
- If etcd encryption is enabled, store the static resources file **separately** from the snapshot for security; however, it is **required** to restore
- etcd encryption only encrypts **values**, not keys (resource types, namespaces, object names remain unencrypted)
- **Automated etcd backups** are a Technology Preview feature requiring `TechPreviewNoUpgrade` feature gate
- Enabling `TechPreviewNoUpgrade` **prevents minor version updates** and **cannot be disabled**
- Retention types for automated backups: `RetentionNumber` (default: 15 backups) or `RetentionSize`

## Commands and Syntax

### Manual etcd Backup
```bash
# 1. Start debug session on control plane node
oc debug --as-root node/<node_name>

# 2. Chroot to host filesystem
chroot /host

# 3. (If proxy enabled) Export proxy variables
export HTTP_PROXY=http://<proxy>:8080
export HTTPS_PROXY=https://<proxy>:8080
export NO_PROXY=<example.com>

# 4. Run backup script
/usr/local/bin/cluster-backup.sh /home/core/assets/backup
```

### Check if cluster-wide proxy is enabled
```bash
oc get proxy cluster -o yaml
```

### Enable Automated Backups (Tech Preview)
```yaml
apiVersion: config.openshift.io/v1
kind: FeatureGate
metadata:
  name: cluster
spec:
  featureSet: TechPreviewNoUpgrade
```

### Single Automated Backup CR
```yaml
apiVersion: operator.openshift.io/v1alpha1
kind: EtcdBackup
metadata:
  name: etcd-single-backup
  namespace: openshift-etcd
spec:
  pvcName: etcd-backup-pvc
```

### Recurring Backup CR
```yaml
apiVersion: config.openshift.io/v1alpha1
kind: Backup
metadata:
  name: etcd-recurring-backup
spec:
  etcd:
    schedule: "20 4 * * *"    # cron schedule
    timeZone: "UTC"
    pvcName: etcd-backup-pvc
```

### Cloud Provider Storage Classes for Recurring Backups
| Provider | accessModes | storageClassName |
|----------|-------------|------------------|
| AWS | ReadWriteMany | efs-sc |
| Google Cloud | ReadWriteMany | filestore-csi |
| Azure | ReadWriteMany | azurefile-csi |

### Verify backup CRDs exist
```bash
oc get crd | grep backup
```

## Relationships
- **etcd Cluster Operator** — maintains the `cluster-backup.sh` script (wrapper around `etcdctl snapshot save`)
- **Disaster Recovery** — backup is prerequisite for restoring cluster state
- **Certificate Rotation** — first rotation at 24 hours post-install; backups before this are invalid
- **Cluster Updates** — always take etcd backup before upgrading; restore requires matching z-stream version
- **etcd Encryption** — affects what's included in the static resources tar file
- **FeatureGate / TechPreviewNoUpgrade** — required for automated backup feature; blocks minor version upgrades
- **PersistentVolumes/PVCs** — automated backups require storage provisioning in the `openshift-etcd` namespace
- **Static Pods** — backup includes kube-apiserver, kube-controller-manager, kube-scheduler, and etcd pod resources

## Exam-Relevant Points
- etcd backup must be taken from **only one** control plane host, not all
- The backup script path is `/usr/local/bin/cluster-backup.sh`
- You must `oc debug --as-root node/<node>` then `chroot /host` before running the backup
- Do **not** back up before the first certificate rotation (24 hours after install)
- Restore requires a backup from the **same z-stream release**
- Two files are produced: a `.db` snapshot and a `.tar.gz` of static pod resources
- Automated backups require `TechPreviewNoUpgrade` feature gate — this is **irreversible** and blocks minor version updates
- The `EtcdBackup` CR (single) uses API `operator.openshift.io/v1alpha1`; the `Backup` CR (recurring) uses `config.openshift.io/v1alpha1`
- PVC for etcd backups must be in the `openshift-etcd` namespace
- Retention types: `RetentionNumber` (default 15) or `RetentionSize`

