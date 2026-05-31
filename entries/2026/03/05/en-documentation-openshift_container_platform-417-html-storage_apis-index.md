---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:00

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Storage APIs reference guide. It serves as an index to the detailed specifications of storage-related API objects. The page itself contains no substantive technical content beyond identifying the scope of the reference documentation.

## Key Concepts
- OpenShift Container Platform exposes **storage API objects** as part of its API surface
- Storage APIs are versioned alongside the platform (this covers OCP 4.17)
- The reference guide documents API object specifications (fields, types, required vs optional)

## Commands and Syntax
No commands or configuration syntax are provided on this index page. The actual API object definitions (e.g., PersistentVolume, PersistentVolumeClaim, StorageClass, CSI objects) would be found in the sub-pages.

## Relationships
- **Kubernetes Storage APIs**: OCP storage APIs extend upstream Kubernetes storage primitives (PV, PVC, StorageClass)
- **CSI (Container Storage Interface)**: OCP 4.x uses CSI as the standard interface for storage providers
- **Operators**: Storage is often managed via operators (e.g., ODF Operator, CSI driver operators)
- **Infrastructure**: Storage APIs connect to cluster infrastructure configuration and cloud provider integrations

## Exam-Relevant Points
- Know that OCP has a dedicated set of **storage API objects** distinct from (but building on) core Kubernetes storage resources
- Storage APIs are part of the broader OCP API surface and follow the same versioning scheme
- Familiarity with the key storage API objects (PersistentVolume, PersistentVolumeClaim, StorageClass, VolumeSnapshot) is expected for certification

