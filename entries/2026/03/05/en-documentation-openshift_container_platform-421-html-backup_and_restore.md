---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/backup_and_restore
source: sources/en-documentation-openshift_container_platform-421-html-backup_and_restore.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:36

## Overview
This is the top-level landing page for the **Backup and Restore** section of OpenShift Container Platform 4.21 documentation. It introduces the topic of backing up cluster data and recovering from disaster scenarios but serves primarily as an index page without detailed technical content.

## Key Concepts
- **Backup and restore** is a first-class operational concern in OpenShift Container Platform
- The section covers both **backing up cluster data** and **recovering from disaster scenarios**
- This applies to OCP 4.21 (and is available across many versions from 3.x through 4.21)

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Detailed procedures are in the child pages covering:
- etcd backup and restore
- Application backup (typically via OADP / Velero)
- Control plane recovery
- Disaster recovery procedures

## Relationships
- **etcd**: The primary datastore for cluster state; etcd backup is the core of cluster backup
- **OADP (OpenShift API for Data Protection)**: The supported operator for application-level backup using Velero
- **Disaster recovery**: Closely related topic covering scenarios like control plane loss, certificate expiry, and quorum loss
- **Cluster administration**: Backup and restore is a key cluster-admin responsibility
- **Storage / Persistent Volumes**: Application backup must account for PV data

## Exam-Relevant Points
- Know that OpenShift backup strategy centers on **etcd snapshots** for cluster state
- **OADP** is the Red Hat-supported solution for application backup and restore (built on Velero)
- Backup and restore is a distinct documentation section — expect exam questions on when and how to back up a cluster
- Understanding disaster recovery scenarios (and which recovery method applies) is critical for certification

