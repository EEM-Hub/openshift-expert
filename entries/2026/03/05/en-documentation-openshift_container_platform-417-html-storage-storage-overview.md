---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/storage-overview
source: sources/en-documentation-openshift_container_platform-417-html-storage-storage-overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:57

## Overview
This page provides a high-level introduction to storage in OpenShift Container Platform 4.17. It covers the glossary of common storage terms, the two broad categories of storage (ephemeral and persistent), the Container Storage Interface (CSI) standard, and dynamic provisioning. It serves as a jumping-off point to deeper storage topics.

## Key Concepts

- **OCP supports multiple storage types** for both on-premise and cloud providers, for persistent and non-persistent data
- **Ephemeral storage**: temporary/transient local storage whose lifetime does not extend beyond the life of the individual pod; cannot be shared across pods
- **Persistent storage**: uses the Kubernetes PV framework; data exists beyond the lifecycle of individual pods
- **Persistent Volume (PV)**: cluster-level storage resource provisioned by administrators
- **Persistent Volume Claim (PVC)**: a request for storage by a developer; abstracts underlying storage details
- **Access modes**: RWO (ReadWriteOnce), ROX (ReadOnlyMany), RWX (ReadWriteMany), RWOP (ReadWriteOncePod)
- **Reclaim policies**: `Retain`, `Recycle`, or `Delete` — determines what happens to a PV after release
- **Storage class**: describes "classes" of storage (QoS levels, backup policies, etc.)
- **Static provisioning**: admin pre-creates PVs; **Dynamic provisioning**: volumes created on-demand
- **CSI (Container Storage Interface)**: vendor-agnostic API spec for managing container storage across CO systems
- **OpenShift Data Foundation (ODF)**: provides agnostic persistent storage supporting file, block, and object storage
- **StatefulSet**: manages deployment/scaling of pods with guarantees about ordering and uniqueness — used for stateful apps
- **fsGroup**: defines a file system group ID of a pod
- **ConfigMap**: injects configuration data into pods via volumes of type `ConfigMap`
- **Supported storage backends include**: Cinder (RHOSP), Fiber Channel, FlexVolume, iSCSI, hostPath, local volumes, NFS, VMDK (vSphere)

## Commands and Syntax
No specific CLI commands on this overview page. Key object references:
- `PersistentVolume` (PV) and `PersistentVolumeClaim` (PVC) are the core Kubernetes API objects
- `StatefulSet` object for stateful application management
- `ConfigMap` volume type for injecting config data

## Relationships
- **Ephemeral storage** links to "Understanding ephemeral storage"
- **Persistent storage** links to "Understanding persistent storage" (PV/PVC lifecycle and configuration)
- **CSI** links to "Using Container Storage Interface (CSI)" — the standard driver model for OCP storage
- **Dynamic provisioning** links to its own topic — eliminates need for pre-provisioned PVs
- **OpenShift Data Foundation** is the Red Hat-supported software-defined storage solution layered on OCP
- **Storage classes** tie into dynamic provisioning (a StorageClass is required for dynamic PV creation)
- **RBAC** controls who can create/manage PVs and PVCs

## Exam-Relevant Points
- Know the four access modes: **RWO, ROX, RWX, RWOP** and what each means
- Know the three reclaim policies: **Retain, Recycle, Delete**
- Understand the difference between **static provisioning** (admin pre-creates PVs) and **dynamic provisioning** (on-demand via StorageClass)
- **PVCs** abstract storage details from developers; **PVs** are the actual cluster storage resources
- **CSI** is the standard API for storage in OCP — replaces in-tree volume plugins
- **Ephemeral storage** does not survive pod restart and cannot be shared across pods
- **StatefulSet** is the correct object for deploying stateful applications with persistent storage
- **OpenShift Data Foundation** provides file, block, and object storage for OCP
- **hostPath** mounts a file/directory from the host node's filesystem — typically restricted in production

