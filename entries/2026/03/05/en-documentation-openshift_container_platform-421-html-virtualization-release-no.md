---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/release-notes
source: sources/en-documentation-openshift_container_platform-421-html-virtualization-release-no.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:01

## Overview

This page covers the release notes for OpenShift Virtualization 4.21, detailing new features, deprecated and removed functionality, Technology Preview features, and known issues. OpenShift Virtualization enables running virtual machine workloads on OpenShift Container Platform and is SVVP-certified for Windows Server workloads.

## Key Concepts

- **SVVP Certification**: OpenShift Virtualization is certified under Microsoft's Windows Server Virtualization Validation Program for RHCOS workers on Intel/AMD CPUs (listed as OCP 4.20 in the SVVP Catalog).
- **Supported guest OS**: Refer to Red Hat's certified guest OS article (KB 973163) for the full compatibility matrix.
- **IBM Secure Execution**: Hardware-based memory encryption for VMs on IBM Z/LinuxONE — now GA (was previously Tech Preview).
- **IBM Cloud bare-metal**: Installing OpenShift Virtualization on IBM Cloud bare-metal nodes via Assisted Installer is now GA.
- **VM disk storage migration**: Now native to OpenShift Virtualization — no longer requires Migration Toolkit for Containers (MTC). Bulk migrations no longer require VMs to be in the same namespace.
- **Custom MAC pool range**: Cluster admins can define custom MAC pool ranges to avoid conflicts with other virtualization solutions.
- **VM import with IP/MAC preservation**: VMs can be imported while keeping original IP and MAC addresses on custom primary layer 2 networks.
- **ClusterUserDefinedNetwork with localnet topology**: Can now be managed via the web console.
- **Memory overcommitment**: Viewable and configurable from the Virtualization page in the web console.
- **`kubevirt_vm_labels` metric**: Exposes VM labels as Prometheus labels; configurable via `kubevirt-vm-labels-config` ConfigMap (`allowlist`/`ignorelist`).
- **Dynamic plugins**: Third-party solutions can be integrated into OpenShift Virtualization web console pages.

## Commands and Syntax

- **VNC preserve session flag**:
  ```
  virtctl vnc <vm-name> --preserve-session
  ```
  Prevents disconnecting an existing VNC session when a new one is attempted.

- **virtctl ssh syntax change** (removed legacy syntax):
  ```bash
  # OLD (removed — no longer works):
  virtctl ssh vm/myvm.mynamespace

  # NEW (required):
  virtctl ssh vmi/<name>
  virtctl ssh vm/<name>
  ```

- **NetworkAttachmentDefinition fix for cnv-bridge migration issue**:
  Change `spec.config.type` from `cnv-bridge` to `bridge` before upgrading from OCP 4.12.

- **wasp-agent upgrade procedure (4.20 → 4.21)**:
  1. Wait for MCP to finish updating infra nodes
  2. Edit `KubeletConfig` to remove `failSwapOn: false`
  3. Wait for MCP to finish updating worker nodes

## Relationships

- **Networking**: Connects to Kubernetes NMState (OVS SLB bonding), NetworkAttachmentDefinition, ClusterUserDefinedNetwork, and Service Mesh (incompatibility with OSSM 3.1.1 / Istio ≥1.25).
- **Storage**: VM disk migration relates to storage classes and PVCs; boot source management ties to DataSource objects and VolumeSnapshots.
- **Monitoring**: New alerts tie into OpenShift Virtualization runbooks and Prometheus metrics.
- **Migration Toolkit for Containers (MTC)**: No longer a prerequisite for VM disk storage class migration.
- **Machine Config Pool (MCP)**: Relevant during upgrades, especially with wasp-agent for workload density.

## Exam-Relevant Points

- **SVVP certification** applies only to RHCOS workers on Intel/AMD — not ARM or other architectures.
- **VM name limit**: Live migration fails if VM name exceeds **47 characters**.
- **cnv-bridge → bridge**: Must change CNI type before upgrading from OCP 4.12 or live migration will fail.
- **Service Mesh compatibility**: Use OSSM 3.0.4 / Istio 1.24.4 with OpenShift Virtualization 4.21 — newer versions are incompatible.
- **HotplugVolume feature gate** is deprecated; replacement is **DeclarativeHotplugVolumes** (which does not support ephemeral volumes).
- **kubevirt-virtctl RPM** for RHEL 8 is removed — no longer supported.
- **Legacy virtctl ssh syntax** (`type/name[.namespace]`) is removed; must use explicit `vmi/<name>` or `vm/<name>`.
- **Node labels** (`feature.node.kubevirt.io`) are **not** automatically removed when uninstalling OpenShift Virtualization — must be cleaned up manually.
- **Service account tokens** become invalid after VM migration (bound to the original pod); use user accounts instead.
- **Multi-arch boot images**: Enabling `enableMultiArchBootImageImport` after initial import creates duplicate boot sources that must be manually cleaned up.
- **VM disk storage migration** is now native (no MTC needed) and supports cross-namespace bulk migration.

