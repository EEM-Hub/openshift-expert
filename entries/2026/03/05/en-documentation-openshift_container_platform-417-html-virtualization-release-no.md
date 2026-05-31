---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/release-notes
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-release-no.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:20

## Overview
This page covers the OpenShift Virtualization 4.17 release notes, detailing new features, deprecated/removed functionality, Technology Preview features, and known issues. OpenShift Virtualization allows running traditional VMs alongside containers as native Kubernetes objects on OpenShift Container Platform 4.17.

## Key Concepts
- **OpenShift Virtualization** runs traditional VMs as native Kubernetes objects, managed via web console or CLI
- **Latest stable release**: OpenShift Virtualization 4.17.33
- **Cluster version requirement**: Must run on OCP 4.17; upgrade OCP first to get latest z-stream
- **CNI provider**: OVN-Kubernetes is the supported network provider
- **SVVP certification**: Certified for Windows Server workloads on RHEL CoreOS workers with Intel/AMD CPUs
- **Guest OS support**: Certified list maintained separately; Windows Server 2025 added in 4.17.1
- **Quick starts**: Available in web console under Help → Quick Starts, filter by "virtualization"

## Commands and Syntax
- **`inferFromVolume`**: Copies `instancetype.kubevirt.io/default-instancetype` and `instancetype.kubevirt.io/default-preference` labels from source container disk to new VM boot volume
- **Custom golden images namespace**: Change from default `openshift-virtualization-os-images` via Virtualization → Overview → Settings → Cluster → General settings → Bootable volumes project
- **Focused view access**: Administrator → Virtualization in web console
- **NetworkAttachmentDefinition migration workaround**: Change `spec.config.type` from `cnv-bridge` to `bridge` before upgrading from OCP 4.12

## Relationships
- **Storage**: `VirtualMachineSnapshot` and `VirtualMachineExport` APIs moved to v1beta1; storage live migration (Tech Preview) requires feature gate enablement in `HyperConverged` CR
- **AAQ Operator**: Provides `ApplicationAwareResourceQuota` and `ApplicationAwareClusterResourceQuota` CRDs for resource quota management without blocking cluster upgrades/maintenance
- **wasp-agent**: Enables memory overcommit by assigning swap to worker nodes and managing pod evictions
- **CDI/Instance types**: Auto-update of `instancetype.kubevirt.io` objects in `ControllerRevisions` — no manual update needed
- **Tekton**: `tekton-tasks-operator` removed; tasks now on ArtifactHub

## Exam-Relevant Points
- OpenShift Virtualization 4.17 requires OCP 4.17 — version alignment is mandatory
- VMs are **native Kubernetes objects** — this is a fundamental architectural point
- **VM eviction strategies** at cluster level are now GA
- **Hot-plug memory and CPU** from web console are now GA
- **Post-copy live migration** is now GA
- **Memory overcommit** uses `wasp-agent` (can decrease performance on highly utilized systems)
- **USB host passthrough**: Cluster admin enables it, then VM owners assign devices
- **Deprecated**: RHEL 8 `kubevirt-virtctl` RPM, `DevPreviewLongLifecycle` profile (now `LongLifecycle`), Windows Server 2012 R2 templates
- **Removed**: CentOS 7 and CentOS Stream 8 images (EOL), `tekton-tasks-operator`
- **Tech Preview**: Storage class migration for VMs, nested virtualization
- **Known issue**: VM name must not exceed 47 characters or live migration fails
- **Known issue**: vTPM data is ephemeral — lost on migration or restart (BitLocker implications)
- **Known issue**: Service account tokens are pod-bound; use user accounts for VMs that migrate
- **Known issue**: Cloning >100 VMs with `csi-clone` can cause Ceph CSI purge failures (restart `ceph-mgr` as workaround)
- **Known issue**: `feature.node.kubevirt.io` labels persist after uninstall — must remove manually

