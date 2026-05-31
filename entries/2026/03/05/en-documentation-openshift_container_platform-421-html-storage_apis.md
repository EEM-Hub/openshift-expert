---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/storage_apis
source: sources/en-documentation-openshift_container_platform-421-html-storage_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:58

## Overview
This is the landing page for the Storage APIs reference guide in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of storage-related API objects. The page itself contains minimal content beyond navigation — the substance lives in the linked sub-pages covering individual storage API resources.

## Key Concepts
- OpenShift Container Platform exposes storage functionality through dedicated **API objects** (Kubernetes custom resources and built-in resources)
- Storage APIs are documented separately from other API groups (e.g., networking, security), indicating storage is a distinct domain within the platform
- The reference covers OCP 4.21 specifically, though storage APIs are available across many versions (back to 3.x)

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The individual API object pages (linked from here) would contain spec/status field definitions, example manifests, and usage details.

## Relationships
- **PersistentVolume / PersistentVolumeClaim**: Core Kubernetes storage APIs extended by OCP
- **StorageClass**: Defines provisioner and parameters for dynamic volume provisioning
- **CSI (Container Storage Interface)**: The plugin framework OCP uses for storage drivers (e.g., `CSIDriver`, `CSINode`, `CSIStorageCapacity`)
- **VolumeSnapshot / VolumeSnapshotContent / VolumeSnapshotClass**: Snapshot APIs for point-in-time copies
- Related to the **Operators** that manage storage backends (e.g., ODF, LVM Storage)
- Connects to **cluster storage configuration** (infrastructure, node, and workload topics)

## Exam-Relevant Points
- Know that OCP storage APIs are a superset of upstream Kubernetes storage APIs
- Understand the distinction between **API objects** (PV, PVC, StorageClass, VolumeSnapshot) and their roles
- Storage APIs span multiple API groups: `v1` (core — PV/PVC), `storage.k8s.io` (StorageClass, CSI objects), `snapshot.storage.k8s.io` (snapshots)
- The storage API reference is version-specific — API fields and supported features can change between OCP releases

