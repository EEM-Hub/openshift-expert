---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/specialized_hardware_and_driver_enablement
source: sources/en-documentation-openshift_container_platform-421-html-specialized_hardware_and_.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:57

## Overview
This is a top-level landing page for the "Specialized hardware and driver enablement" section of OpenShift Container Platform 4.21 documentation. It introduces the concept of hardware enablement on OpenShift but contains minimal substantive content itself — it serves as an index to sub-topics covering driver and hardware support.

## Key Concepts
- **Hardware enablement** refers to the mechanisms OpenShift provides to support specialized hardware devices (GPUs, FPGAs, NICs, etc.) on cluster nodes.
- This is a documentation category rather than a single feature — it encompasses multiple sub-topics related to making non-standard hardware usable within an OpenShift cluster.
- Relevant sub-areas typically include: Node Feature Discovery (NFD), the Kernel Module Management (KMM) Operator, and driver containers.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page.

## Relationships
- **Node Feature Discovery (NFD):** Detects hardware features on nodes and labels them for scheduling.
- **Kernel Module Management (KMM) Operator:** Manages out-of-tree kernel modules and driver containers.
- **Machine management / Node configuration:** Hardware enablement ties into how nodes are provisioned and configured.
- **OperatorHub:** Specialized hardware operators (e.g., NVIDIA GPU Operator) are typically installed via OLM.
- **Security / SCCs:** Driver containers and kernel modules may require privileged access.

## Exam-Relevant Points
- Understand that OpenShift has a dedicated documentation area for specialized hardware — this signals it is a distinct operational concern.
- Know the general approach: hardware is enabled through Operators, driver containers, and node labeling rather than manual kernel-level configuration.
- The page exists across many OCP versions (3.x through 4.21), indicating hardware enablement is a long-standing and foundational topic.

