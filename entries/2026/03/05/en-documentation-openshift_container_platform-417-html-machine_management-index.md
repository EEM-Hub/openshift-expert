---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/index
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:09

## Overview
The Machine Management section of OpenShift Container Platform 4.17 documentation covers adding and maintaining cluster machines. It encompasses both automated machine management capabilities built into OCP and manual machine management tasks. Not all tasks are available across all installation types.

## Key Concepts
- **Machine management** refers to the processes for adding, removing, and maintaining the compute and control plane machines in an OCP cluster
- OCP provides **enhanced automatic machine management** functions that automate many infrastructure tasks
- Some machine management tasks are **manual** and require direct administrator intervention
- Machine management capabilities vary by **installation type** (e.g., IPI vs UPI, cloud vs bare metal)

## Commands and Syntax
This is a top-level index page; specific commands and procedures are in sub-pages covering topics such as:
- Machine sets and machine pools
- Machine autoscaling
- Node management
- Machine health checks
- Machine config operator and machine config pools

## Relationships
- **Cluster installation type** determines which machine management features are available (IPI installations on cloud providers get full MachineSet/MachineAPI support; UPI and bare-metal may have limited automation)
- Connects to **Nodes** — machines are the infrastructure layer; nodes are the Kubernetes abstraction running on them
- Relates to **Infrastructure providers** (AWS, Azure, GCP, vSphere, bare metal, etc.) which dictate available machine management APIs
- Ties into **cluster scaling** and **autoscaling** for workload-driven capacity management
- Connects to **Machine Config Operator (MCO)** for OS-level configuration of machines

## Exam-Relevant Points
- Not all machine management tasks are available in all installation types — know which features require IPI vs UPI
- OCP distinguishes between **automatic** (MachineAPI-driven) and **manual** machine management
- Understanding the difference between Machines, MachineSets, and Nodes is fundamental
- Machine management is a top-level operational domain in OCP administration, covering Day 2 operations for cluster infrastructure

