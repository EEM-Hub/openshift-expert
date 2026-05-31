---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/backup_and_restore/backup-restore-overview
source: sources/en-documentation-openshift_container_platform-417-html-backup_and_restore-backup.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:30

## Overview
This page covers the two main categories of backup and restore in OpenShift Container Platform 4.17: **control plane backup/restore** (centered on etcd) and **application backup/restore** (using OADP/Velero). It describes when and why backups are needed, the tools involved, and the requirements for each approach.

## Key Concepts
- **etcd** is the key-value store that persists the state of all resource objects in OpenShift — backing it up is essential for disaster recovery
- **Graceful shutdown/restart** — clusters can be stopped and restarted; etcd must be backed up *before* shutdown
- **Cluster certificates expire one year after installation** — expired control plane certs are auto-retrieved, but CSRs must still be manually approved
- **OADP (OpenShift API for Data Protection)** — the supported method for application-level backup and restore; built on Velero
- **OADP operates at namespace granularity** — backs up Kubernetes resources, internal images, and persistent volumes
- **PV backup methods**: native cloud snapshots, CSI snapshots, or file-system backup (Kopia/Restic)
- **Restic** is installed by default with the OADP Operator as a non-snapshot PV backup option
- **CloudStorage API for S3** is Technology Preview only — not supported for production
- **OADP 1.1.x** is required for CSI backup on OCP 4.11+; OADP 1.0.x uses `snapshot.storage.k8s.io/v1beta1` which is absent on 4.11+

## Commands and Syntax
- **Backup CR** — create a `Backup` custom resource to back up applications
- **Restore CR** — create a `Restore` custom resource to restore applications
- **Backup hooks** — run commands before/after backup operations
- **Restore hooks** — run commands in init containers or app containers during restore
- **Scheduled backups** — configurable through OADP

## Relationships
- **etcd** ↔ control plane health, quorum, disaster recovery
- **OADP** ↔ Velero, CSI, storage providers (AWS, Azure, GCP, ODF, Ceph)
- **Machine lifecycle hooks** — quorum protection during machine deletion relates to etcd member management
- **Certificate management** — cluster restart depends on cert validity; ties to CSR approval process
- **Graceful shutdown/restart** — prerequisite workflow before/after etcd backup

## Exam-Relevant Points
- You **must** back up etcd before shutting down a cluster
- etcd backup is used to restore cluster state after disaster (quorum loss, accidental deletion, node failure)
- Cluster certificates expire **one year** after installation
- OADP requires **cluster-admin** role and **object storage** (S3-compatible, AWS, Azure, GCP, ODF, IBM Cloud)
- OADP uses **Velero** under the hood
- For CSI snapshots on OCP 4.11+, you need **OADP 1.1.x** (not 1.0.x)
- Restic/Kopia is the alternative when snapshot APIs are unavailable
- CloudStorage API for S3 is **Technology Preview** — not production-supported
- Three disaster scenarios: non-functional cluster after restart, accidental deletion, control plane host loss (etcd quorum loss)
- You can replace an unhealthy etcd member without full cluster restore

