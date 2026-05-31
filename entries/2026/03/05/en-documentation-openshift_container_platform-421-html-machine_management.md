---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/machine_management
source: sources/en-documentation-openshift_container_platform-421-html-machine_management.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:48

## Overview
The Machine Management section of OpenShift Container Platform 4.21 documentation covers adding and maintaining cluster machines. It encompasses both automated machine management capabilities built into OCP and manual machine management tasks, with availability varying by installation type.

## Key Concepts
- **Machine management** refers to the set of operations for adding, removing, and maintaining the compute and infrastructure machines that form an OCP cluster
- OCP provides **enhanced automatic machine management** functions that can handle machine lifecycle without manual intervention
- **Not all machine management tasks are available in all installation types** — the installation method (IPI, UPI, cloud, bare metal, etc.) determines which automated features are available
- Machine management spans both control plane and worker node operations

## Commands and Syntax
The landing page does not include specific commands — these are contained in the sub-pages of the Machine Management section.

## Relationships
- **Installation type** directly determines which machine management features are available (IPI installations typically offer more automation than UPI)
- Related to **MachineSet**, **Machine**, and **MachineHealthCheck** custom resources managed by the Machine API
- Connects to **cluster scaling** — both manual and autoscaling approaches
- Relates to **infrastructure nodes** and **worker nodes** configuration
- Ties into **Machine Config Operator (MCO)** for node configuration management

## Exam-Relevant Points
- Machine management capabilities differ by installation type — know which features require IPI vs. UPI
- OCP distinguishes between **automatic** (Machine API-driven) and **manual** machine management approaches
- This is a top-level organizational topic — exam questions will drill into sub-topics like MachineSets, autoscaling, and machine health checks

