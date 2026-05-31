---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/index
source: sources/en-documentation-openshift_container_platform-417-html-storage-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:56

## Overview
This is the top-level landing page for the Storage section of OpenShift Container Platform 4.17 documentation. It serves as an index for configuring persistent volumes from various storage backends and managing dynamic storage allocation from Pods. The page itself contains no substantive technical content beyond introducing the section.

## Key Concepts
- **Persistent Volumes** — Storage resources provisioned from various storage backends for use by workloads
- **Dynamic Allocation** — Storage can be dynamically provisioned and attached to Pods
- **Storage Backends** — OpenShift supports multiple storage backends (details in sub-pages)

## Commands and Syntax
None on this page (index page only).

## Relationships
- Parent topic for all storage-related documentation in OpenShift 4.17
- Sub-topics likely include: PersistentVolumes (PVs), PersistentVolumeClaims (PVCs), StorageClasses, CSI drivers, dynamic provisioning, ephemeral storage, and specific backend configurations (NFS, iSCSI, Ceph, etc.)
- Connects to **Pod configuration** (how Pods request and mount storage)
- Connects to **Operators** (storage operators like ODF/OpenShift Data Foundation)

## Exam-Relevant Points
- OpenShift storage model is built on Kubernetes persistent volume concepts (PVs, PVCs, StorageClasses)
- Understanding the relationship between Pods and persistent storage is fundamental
- Dynamic vs. static provisioning is a key distinction

---

*Note: This was a section index page with minimal content. The substantive material lives in its sub-pages.*

