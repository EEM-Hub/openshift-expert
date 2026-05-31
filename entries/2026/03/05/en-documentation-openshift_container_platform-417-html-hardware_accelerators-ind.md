---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_accelerators/index
source: sources/en-documentation-openshift_container_platform-417-html-hardware_accelerators-ind.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:19

## Overview
This is the landing page for the Hardware Accelerators section of OpenShift Container Platform 4.17 documentation. It covers installing and configuring GPU Operators supported by Red Hat OpenShift AI to provide hardware acceleration capabilities for AI/ML applications.

## Key Concepts
- **Hardware accelerators** in OpenShift refer primarily to GPUs used for AI/ML workloads
- **GPU Operators** are the mechanism for enabling GPU hardware acceleration on OpenShift
- Hardware acceleration is tightly integrated with **Red Hat OpenShift AI** (formerly RHODS)
- The focus is on accelerating **artificial intelligence and machine learning (AI/ML)** application development and inference

## Commands and Syntax
- No specific commands provided on this landing page; subpages cover installation and configuration of GPU Operators.

## Relationships
- **OpenShift AI (RHOAI)**: Hardware accelerators are a foundational component enabling OpenShift AI workloads
- **GPU Operators**: The NVIDIA GPU Operator and similar operators are installed via OLM to expose GPU resources to pods
- **Node Feature Discovery (NFD)**: Typically a prerequisite — NFD detects GPU hardware on nodes so the GPU Operator can manage them
- **Machine sets / node labels**: GPU-capable nodes are often managed via dedicated machine sets or labeled for scheduling
- **Scheduler / taints and tolerations**: GPU workloads use resource requests (e.g., `nvidia.com/gpu`) and node affinity to land on accelerator-equipped nodes

## Exam-Relevant Points
- GPU support in OpenShift is delivered through **Operators** (not manual driver installation)
- Hardware accelerators are positioned under the **OpenShift AI** umbrella for AI/ML use cases
- Understanding the relationship between **NFD Operator → GPU Operator → GPU resource availability** is key
- This feature is available in OpenShift Container Platform **4.17** (and other supported versions)

