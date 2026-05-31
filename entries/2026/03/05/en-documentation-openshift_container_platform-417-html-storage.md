---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage
source: sources/en-documentation-openshift_container_platform-417-html-storage.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:58

## Overview
This is the top-level landing page for the **Storage** section of OpenShift Container Platform 4.17 documentation. It serves as an index for configuring persistent volumes from various storage backends and managing dynamic allocation from Pods. The page itself contains no substantive technical content beyond this framing.

## Key Concepts
- **Persistent Volumes (PVs)** — storage resources provisioned from various backends for use by Pods
- **Dynamic Allocation** — storage provisioned on-demand rather than pre-provisioned by an administrator
- **Storage Backends** — multiple backend types are supported (details in sub-pages)
- Storage configuration and management is a distinct administrative domain in OpenShift

## Commands and Syntax
None provided on this landing page.

## Relationships
- Parent topic of all storage-related subtopics including:
  - Persistent Volume Claims (PVCs)
  - StorageClasses and dynamic provisioning
  - CSI drivers
  - Specific backend configurations (NFS, iSCSI, Ceph, cloud provider storage, etc.)
- Connects to **Pod** configuration (how workloads consume storage)
- Relates to **cluster administration** (provisioning and managing storage infrastructure)

## Exam-Relevant Points
- OpenShift storage revolves around two core operations: **configuring persistent volumes** from backends and **managing dynamic allocation** from Pods
- Understanding the PV/PVC lifecycle and how Pods consume storage is foundational
- Multiple storage backends are supported — expect to know which are available and how they differ

