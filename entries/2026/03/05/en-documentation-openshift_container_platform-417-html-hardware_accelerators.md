---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_accelerators
source: sources/en-documentation-openshift_container_platform-417-html-hardware_accelerators.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:20

## Overview
This is the landing page for the Hardware Accelerators section of OpenShift Container Platform 4.17 documentation. It covers the installation and configuration of GPU Operators supported by Red Hat OpenShift AI, enabling hardware acceleration for AI/ML workloads.

## Key Concepts
- **Hardware accelerators** in OpenShift refer primarily to GPUs used for AI/ML workloads
- **GPU Operators** are the mechanism for enabling GPU hardware acceleration on OpenShift
- Hardware acceleration is tightly integrated with **Red Hat OpenShift AI** (formerly RHODS)
- The focus is on creating **artificial intelligence and machine learning (AI/ML) applications**

## Commands and Syntax
No specific commands provided on this landing page — detailed procedures are in sub-pages.

## Relationships
- **OpenShift AI**: Hardware accelerators are a prerequisite/enabler for OpenShift AI workloads
- **Operators**: GPU support is delivered via Operators (likely NVIDIA GPU Operator and related)
- **Node Feature Discovery (NFD)**: Typically required to detect GPU hardware on nodes
- **Machine sets / node configuration**: GPU-enabled nodes often require specific machine sets or taints/tolerations
- **Scheduling**: GPU workloads use extended resources for scheduling (e.g., `nvidia.com/gpu`)

## Exam-Relevant Points
- GPU support in OpenShift is delivered through **GPU Operators**, not manual driver installation
- Hardware accelerators documentation is specifically scoped to **AI/ML use cases**
- This capability is associated with **OpenShift AI**, not base OpenShift alone
- Available from OCP 4.17 onward in this documentation structure

