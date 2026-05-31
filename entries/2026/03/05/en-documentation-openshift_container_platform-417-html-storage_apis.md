---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:03

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Storage APIs reference guide. It serves as an index to the detailed specifications of storage-related API objects. The page itself contains minimal content beyond navigation and metadata.

## Key Concepts
- OpenShift Container Platform exposes **storage API objects** as part of its API surface
- Storage APIs are documented separately from other API categories (e.g., networking, security)
- The reference covers API object specifications — the schema and fields for each storage-related resource

## Commands and Syntax
No commands or configuration syntax are provided on this index page.

## Relationships
- **Kubernetes Storage Primitives**: Storage APIs wrap and extend Kubernetes storage concepts (PersistentVolumes, PersistentVolumeClaims, StorageClasses, CSI drivers)
- **OpenShift-specific extensions**: OpenShift may add custom resources or annotations on top of upstream Kubernetes storage APIs
- **Related API categories**: Storage APIs sit alongside other OCP API groups (networking, security, operator, etc.)
- **CSI (Container Storage Interface)**: The storage APIs interact with CSI drivers for dynamic provisioning and volume management

## Exam-Relevant Points
- Storage APIs are a distinct API category in OpenShift Container Platform
- Understanding the API object structure (spec, status, metadata) is foundational for working with storage resources programmatically
- The storage API surface spans multiple Kubernetes and OpenShift resource types (PV, PVC, StorageClass, VolumeSnapshot, etc.)

---

**Note**: This source page is an index/landing page with minimal substantive content. The actual storage API specifications would be found in the linked sub-pages covering individual API objects.

