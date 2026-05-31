---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/hardware_accelerators
source: sources/en-documentation-openshift_container_platform-421-html-hardware_accelerators.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:40

## Overview
This is the landing page for the Hardware Accelerators section of OpenShift Container Platform 4.21 documentation. It covers the installation and configuration of GPU Operators supported by Red Hat OpenShift AI, which provide hardware acceleration capabilities for building AI/ML applications.

## Key Concepts
- **Hardware accelerators** in OpenShift refer primarily to GPUs used for AI/ML workloads
- **GPU Operators** are the mechanism through which hardware acceleration is managed in OpenShift
- Hardware acceleration support is tied to **Red Hat OpenShift AI** (formerly RHOAI / Open Data Hub)
- GPU Operators must be explicitly installed and configured — they are not enabled by default

## Commands and Syntax
- No specific commands provided on this landing page; detailed procedures are in sub-pages covering GPU Operator installation and configuration.

## Relationships
- **OpenShift AI (RHOAI)**: Hardware accelerators are a prerequisite for GPU-accelerated AI/ML workloads in OpenShift AI
- **Operators / OLM**: GPU Operators are installed via the Operator Lifecycle Manager
- **Node Feature Discovery (NFD)**: Typically required alongside GPU operators to detect hardware capabilities on nodes
- **NVIDIA GPU Operator**: The primary GPU operator supported for NVIDIA hardware
- **Machine management**: GPU-enabled nodes may require specific machine sets or bare-metal configurations
- **Device plugins**: Kubernetes device plugin framework underlies how GPUs are exposed to pods

## Exam-Relevant Points
- GPU support in OpenShift requires installing a **GPU Operator** — it is not built into the platform by default
- Hardware accelerators documentation is specifically scoped to **AI/ML use cases** via OpenShift AI
- Know that GPU Operators are the supported method (not manual device plugin configuration) for production GPU workloads
- This feature is available in OpenShift Container Platform **4.21** (current version context)

