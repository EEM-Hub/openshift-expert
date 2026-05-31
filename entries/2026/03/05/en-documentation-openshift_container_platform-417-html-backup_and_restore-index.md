---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/backup_and_restore/index
source: sources/en-documentation-openshift_container_platform-417-html-backup_and_restore-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:31

## Overview
This is the landing page for the **Backup and Restore** section of OpenShift Container Platform 4.17 documentation. It serves as an index for instructions on backing up cluster data and recovering from various disaster scenarios. The actual detailed content lives in sub-pages.

## Key Concepts
- **Backup and restore** is a top-level documentation category in OpenShift, indicating its importance to cluster operations
- Covers both **backing up cluster data** and **recovering from disaster scenarios**
- Applies to OpenShift Container Platform 4.17 (with versions available back to 3.x)
- This is a multi-page documentation set (available in multi-page, single-page, and PDF formats)

## Commands and Syntax
No commands or configuration syntax are present on this index page. Detailed procedures are in child pages covering topics such as:
- etcd backup and restore
- Application backup via OADP (OpenShift API for Data Protection)
- Control plane recovery
- Disaster recovery procedures

## Relationships
- **etcd**: The primary datastore for cluster state; etcd backup/restore is the core of cluster-level backup
- **OADP (OpenShift API for Data Protection)**: The supported solution for application-level backup and restore, built on Velero
- **Disaster recovery**: Procedures for recovering from scenarios like lost control plane nodes or corrupted etcd
- **Cluster administration**: Backup and restore is a critical cluster-admin responsibility
- **Storage / Persistent Volumes**: Application data protection depends on storage provider snapshot capabilities

## Exam-Relevant Points
- Backup and restore is a **distinct top-level topic** in OpenShift — expect exam questions on it
- Know the difference between **cluster-level backup** (etcd snapshots) and **application-level backup** (OADP/Velero)
- etcd backup is the primary mechanism for protecting cluster state (API objects, configuration)
- OADP is the Red Hat-supported operator for backing up application workloads and persistent volumes
- Disaster recovery procedures are documented for multiple failure scenarios (this suggests scenario-based exam questions)

