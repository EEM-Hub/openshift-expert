---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/storage
source: sources/en-documentation-openshift_container_platform-421-html-storage.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:58

## Overview
This is the top-level landing page for the **Storage** section of OpenShift Container Platform 4.21 documentation. It introduces the storage subsystem, which covers configuring persistent volumes from various storage backends and managing dynamic storage allocation from Pods.

## Key Concepts
- **Persistent Volumes (PVs)**: Storage resources provisioned from various backend storage systems for use by OpenShift workloads.
- **Dynamic Allocation**: Storage can be dynamically provisioned and attached to Pods on demand, rather than requiring manual pre-provisioning.
- **Storage Backends**: OpenShift supports multiple storage backends (the specific backends are covered in sub-pages).
- This is an **index page** — the detailed content lives in child pages covering specific storage topics (CSI drivers, persistent volume claims, storage classes, etc.).

## Commands and Syntax
No commands or configuration syntax are provided on this landing page.

## Relationships
- **Pods**: Storage is consumed by Pods; dynamic allocation ties storage lifecycle to Pod requirements.
- **Persistent Volume Claims (PVCs)**: The mechanism by which Pods request storage (covered in sub-pages).
- **Storage Classes**: Define different tiers/types of storage available for dynamic provisioning.
- **CSI (Container Storage Interface)**: The standard plugin architecture for storage backends in OpenShift 4.x.
- **Infrastructure/Installation**: Storage backend availability depends on the underlying infrastructure (cloud provider, bare metal, etc.).

## Exam-Relevant Points
- OpenShift uses **persistent volumes** and **dynamic provisioning** as its core storage model.
- Understanding the relationship between **PVs, PVCs, StorageClasses, and Pods** is fundamental.
- Storage configuration is a key administrative task tested on OpenShift certification exams (EX280/EX380).
- This section applies to **OCP 4.21** — be aware of version-specific storage features and deprecations.

