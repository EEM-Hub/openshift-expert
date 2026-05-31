---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes
source: sources/en-documentation-openshift_container_platform-417-html-nodes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:00

## Overview
This is the top-level landing page for the **Nodes** section of OpenShift Container Platform 4.17 documentation. It serves as an index for configuring and managing nodes, Pods, and containers in an OpenShift cluster, covering scheduling, placement, jobs, DaemonSets, and cluster efficiency tasks.

## Key Concepts
- **Nodes** are the worker and control plane machines that run containerized workloads in an OpenShift cluster
- The Nodes documentation scope includes:
  - Configuring and managing nodes
  - Configuring and managing Pods and containers
  - Pod scheduling and placement
  - Jobs and DaemonSets for automating tasks
  - Cluster efficiency optimization

## Commands and Syntax
No specific commands on this landing page — it is a navigational index pointing to sub-topics.

## Relationships
- **Pods and containers** run on nodes — node configuration directly affects workload behavior
- **Pod scheduling and placement** (covered in sub-pages) ties into the scheduler, taints/tolerations, node selectors, and affinity rules
- **Jobs and DaemonSets** are workload types managed at the node level — DaemonSets ensure a Pod runs on every (or selected) node(s)
- Connects to **Machine Management** (machine sets, machine config pools) for provisioning and configuring the underlying node infrastructure
- Connects to **Cluster Administration** for broader operational concerns

## Exam-Relevant Points
- Understand the distinction between **control plane nodes** (masters) and **worker nodes**
- Know that OpenShift nodes run as RHCOS (Red Hat Enterprise Linux CoreOS) or RHEL
- Be able to configure Pod scheduling using node selectors, taints/tolerations, and affinity/anti-affinity rules
- Understand DaemonSets (one Pod per node) vs. Jobs (run-to-completion tasks) vs. CronJobs (scheduled tasks)
- Node management is a core exam domain — expect questions on node status, labels, and resource management

