---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/nodes
source: sources/en-documentation-openshift_container_platform-421-html-nodes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:51

## Overview
This is the top-level landing page for the **Nodes** section of OpenShift Container Platform 4.21 documentation. It serves as an index for configuring and managing nodes, Pods, and containers in an OCP cluster, covering scheduling, placement, jobs, DaemonSets, and general cluster efficiency tasks.

## Key Concepts
- **Nodes** are the fundamental compute units in an OpenShift cluster — they run workloads as Pods and containers.
- Node management encompasses configuration, scheduling, placement, and automation of tasks.
- **Pods** are the smallest deployable units, running on nodes.
- **DaemonSets** ensure a copy of a Pod runs on all (or selected) nodes — used for node-level agents (logging, monitoring, networking).
- **Jobs** provide a mechanism for running tasks to completion (batch workloads).
- Pod **scheduling and placement** controls which nodes run which workloads (via taints, tolerations, node selectors, affinity rules).

## Commands and Syntax
No specific commands are provided on this index page. Sub-topics would cover:
- `oc get nodes` — list cluster nodes
- `oc describe node <name>` — inspect node details
- `oc adm cordon/uncordon` — mark nodes as unschedulable/schedulable
- `oc adm drain` — evacuate pods before maintenance

## Relationships
- **Machine API / Machine Sets** — automate node provisioning and scaling
- **Cluster Infrastructure** — nodes are provisioned on underlying infrastructure (cloud, bare metal, vSphere)
- **Networking** — each node runs components like kube-proxy or OVN-Kubernetes for pod networking
- **Storage** — nodes host local storage and attach persistent volumes
- **Monitoring** — node health feeds into cluster monitoring and alerting
- **Scheduling** — the kube-scheduler places Pods onto nodes based on resource requests, affinity, taints/tolerations

## Exam-Relevant Points
- Understand the difference between **control plane nodes** (run API server, etcd, controllers) and **worker nodes** (run application workloads).
- Know how to **cordon, drain, and uncordon** nodes for maintenance.
- Understand **Pod scheduling** mechanisms: node selectors, node affinity, taints and tolerations.
- Know what **DaemonSets** are and when to use them (per-node workloads like log collectors).
- Know that **Jobs** and **CronJobs** handle batch and scheduled tasks respectively.
- Understand node **resource management** — requests, limits, and how they affect scheduling decisions.

