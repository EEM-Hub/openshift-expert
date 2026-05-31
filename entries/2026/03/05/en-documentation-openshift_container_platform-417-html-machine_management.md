---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management
source: sources/en-documentation-openshift_container_platform-417-html-machine_management.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:11

## Overview
The Machine Management section of OpenShift Container Platform 4.17 documentation covers adding and maintaining cluster machines. It encompasses both automated machine management capabilities built into OCP and manual machine management tasks. Not all tasks are available across all installation types.

## Key Concepts
- **Machine management** refers to the processes for adding, removing, and maintaining the compute and control plane machines that form an OCP cluster
- OCP provides **enhanced automatic machine management** functions that automate certain cluster scaling and maintenance tasks
- Machine management capabilities vary by **installation type** — not all features are available on all platforms (e.g., bare metal vs. cloud providers)
- There is a distinction between **automatic** (operator-driven) and **manual** machine management workflows

## Commands and Syntax
This is a landing page; specific commands and procedures are in sub-pages covering topics like MachineSets, MachineAutoscaler, MachineHealthChecks, etc.

## Relationships
- **MachineSet**: Defines templates for creating machines on supported platforms
- **Machine API**: The operator-level API that manages machine lifecycle
- **MachineAutoscaler / ClusterAutoscaler**: Automatic scaling of machines based on workload demand
- **MachineHealthCheck**: Monitors machine health and triggers remediation
- **Node management**: Machines underpin nodes; machine management is the infrastructure layer beneath node management
- **Installation type**: Determines which machine management features are available (IPI vs. UPI, cloud vs. bare metal)

## Exam-Relevant Points
- Not all machine management tasks are available in all installation types — expect questions about which features require IPI (Installer-Provisioned Infrastructure)
- OCP distinguishes between automatic (Machine API-driven) and manual machine management
- Machine management is a distinct domain from node management — machines are the infrastructure resources, nodes are the Kubernetes abstraction running on them
- This applies to OCP 4.17 (and the 4.x line generally); the Machine API is a core differentiator of OCP vs. upstream Kubernetes

