---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_accelerators/about-hardware-accelerators
source: sources/en-documentation-openshift_container_platform-417-html-hardware_accelerators-abo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:18

## Overview
OpenShift Container Platform 4.17 supports hardware accelerators—specialized processing units critical for AI/ML workloads including training and serving large language models. Red Hat provides an optimized platform combining RHEL, OpenShift, and OpenShift AI to enable these accelerators at both the Linux kernel/userspace and Kubernetes layers.

## Key Concepts
- **Hardware accelerators** are specialized processing units that augment standard CPUs for data-intensive and AI/ML workloads
- Four types of accelerators supported by OCP:
  - **GPUs** (Graphical Processing Units)
  - **NPUs** (Neural Processing Units)
  - **ASICs** (Application-Specific Integrated Circuits)
  - **DPUs** (Data Processing Units)
- **Hardware Operators** use the Kubernetes operator framework to enable accelerator resources on a cluster
- **Device plugins** can be deployed manually or as a DaemonSet to register GPUs in the cluster
- Accelerators can work in **disconnected environments** for secure development and testing
- Red Hat combines **OpenShift AI** + **OpenShift Container Platform** into a single enterprise AI application platform

## Commands and Syntax
No specific CLI commands on this page. Accelerator enablement is done through:
- Installing Hardware Operators (e.g., NVIDIA GPU Operator)
- Deploying device plugins manually or as DaemonSets

## Relationships
- **Operators**: Hardware Operators are the mechanism for enabling accelerators on OCP
- **OpenShift AI (RHOAI)**: The AI/ML platform that layers on top of OCP to consume accelerator resources
- **RHEL**: The underlying OS where kernel-level accelerator support is provided
- **DaemonSets**: Used for deploying device plugins across nodes
- **Disconnected/air-gapped clusters**: Accelerators are designed to function in these secure environments

## Exam-Relevant Points
- Three specific hardware accelerators supported: **NVIDIA GPU**, **AMD Instinct GPU**, **Intel Gaudi**
- Know the four accelerator types: GPU, NPU, ASIC, DPU
- Device plugins register GPUs in the cluster and can be deployed as **DaemonSets**
- Hardware Operators are the primary mechanism for enabling accelerators
- OpenShift AI + OCP together form the enterprise AI application platform
- Accelerators support the full AI/ML lifecycle: training, testing, iteration, integration, promotion, and serving

