---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/
source: sources/en-documentation-openshift_container_platform-417-html-virtualization.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:23

## Overview
This is the landing page for OpenShift Virtualization documentation in OpenShift Container Platform 4.17. It serves as the entry point to installation, usage, and release notes for OpenShift Virtualization — the feature that allows running virtual machines alongside containers on the same platform.

## Key Concepts
- **OpenShift Virtualization** is the integrated virtualization solution within OpenShift Container Platform, enabling users to run and manage virtual machine (VM) workloads alongside containerized applications.
- Built on the **KubeVirt** upstream project, it extends Kubernetes with VM lifecycle management.
- Available as an **Operator** installed via the OperatorHub.
- Targets workloads that cannot easily be containerized (legacy apps, Windows workloads, etc.), allowing a unified platform for both VMs and containers.
- Supported from OCP 4.x onward; this page covers **version 4.17**.

## Commands and Syntax
This landing page does not include specific commands. Key operational areas covered in sub-pages include:
- Installing the OpenShift Virtualization Operator
- Creating and managing VirtualMachine (VM) and VirtualMachineInstance (VMI) custom resources
- Live migration, snapshots, and cloning of VMs
- Networking and storage configuration for VMs

## Relationships
- **Operators / OperatorHub**: OpenShift Virtualization is deployed as an Operator via OLM.
- **Networking**: Integrates with OCP networking (multus, bridge, SR-IOV) for VM connectivity.
- **Storage**: Uses PersistentVolumeClaims and DataVolumes (CDI) for VM disk management.
- **Node management**: VMs run on worker nodes; node scheduling, taints/tolerations, and live migration policies apply.
- **Templates and instance types**: VM creation leverages templates and instance type resources.

## Exam-Relevant Points
- OpenShift Virtualization is an **Operator-based** feature — know that it is installed via OperatorHub, not built into the base platform.
- It allows running **VMs and containers side by side** on the same OpenShift cluster — this is a key differentiator frequently tested.
- Based on the **KubeVirt** project (upstream open-source).
- Key custom resources: `VirtualMachine`, `VirtualMachineInstance`, `DataVolume`.
- Requires **bare-metal or supported nested-virt infrastructure** — not supported on all cloud providers without specific enablement.
- **Live migration** requires shared storage (RWX access mode).

