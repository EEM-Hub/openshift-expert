---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/backup_and_restore
source: sources/en-documentation-openshift_container_platform-417-html-backup_and_restore.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:32

## Overview
This is the top-level landing page for the **Backup and Restore** section of OpenShift Container Platform 4.17 documentation. It introduces the overall topic of backing up cluster data and recovering from disaster scenarios. The page itself serves as an index to more detailed sub-topics rather than containing substantive technical content.

## Key Concepts
- **Backup and restore** is a first-class operational concern in OpenShift Container Platform
- The scope covers both **backing up cluster data** and **recovering from disaster scenarios**
- This applies to OCP 4.17 (and is available across many versions from 3.x through 4.x)

## Commands and Syntax
No specific commands or configuration syntax are provided on this index page. Detailed procedures are found in the child pages covering:
- etcd backup and restore
- Application backup (typically via OADP — OpenShift API for Data Protection)
- Control plane recovery
- Disaster recovery procedures

## Relationships
- **etcd**: The primary backing store for all cluster state; etcd backup is the core of cluster backup
- **OADP (OpenShift API for Data Protection)**: The supported method for backing up and restoring applications, built on Velero
- **Disaster Recovery**: Closely related — restore procedures are the response to disaster scenarios
- **Cluster Administration**: Backup and restore is a key cluster-admin responsibility
- **Storage / Persistent Volumes**: Application data on PVs must be backed up separately from cluster state

## Exam-Relevant Points
- Know that **etcd backup** is the fundamental cluster-level backup mechanism in OpenShift
- Understand the difference between **cluster backup** (etcd/control plane) and **application backup** (OADP/Velero)
- Backup and restore is a documented operational procedure — expect questions on when and how to perform etcd snapshots
- OADP is the Red Hat-supported solution for application-level backup and restore on OpenShift
- Disaster recovery scenarios (e.g., loss of control plane nodes) require etcd restore procedures

