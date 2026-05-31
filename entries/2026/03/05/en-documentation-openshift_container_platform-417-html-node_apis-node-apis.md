---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis/node-apis
source: sources/en-documentation-openshift_container_platform-417-html-node_apis-node-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:51

## Overview
This page provides a reference index of the Node-related API resources available in OpenShift Container Platform 4.17. It lists five core API objects that deal with worker nodes, performance tuning, runtime classes, and system-level configuration across cluster nodes.

## Key Concepts
- **Node [v1]** — A worker node in Kubernetes; each node has a unique identifier stored in etcd.
- **PerformanceProfile [performance.openshift.io/v2]** — An OpenShift-specific CRD for defining performance tuning profiles (CPU isolation, NUMA topology, hugepages, etc.).
- **Profile [tuned.openshift.io/v1]** — A specification resource used by the Tuned operator to apply node-level tuning.
- **RuntimeClass [node.k8s.io/v1]** — Defines a class of container runtime supported in the cluster; referenced in PodSpec to control which runtime runs a pod's containers. The Kubelet resolves the RuntimeClassName before running the pod.
- **Tuned [tuned.openshift.io/v1]** — A collection of rules for cluster-wide deployment of node-level sysctls and custom tuning. Rules are translated and distributed to containerized Tuned daemons on every node via the **cluster-node-tuning-operator**.

## Commands and Syntax
No CLI commands on this page — it is an API reference index. The relevant API groups are:
- `v1` (core) — Node
- `performance.openshift.io/v2` — PerformanceProfile
- `tuned.openshift.io/v1` — Profile, Tuned
- `node.k8s.io/v1` — RuntimeClass

## Relationships
- **PerformanceProfile** and **Tuned/Profile** both relate to node-level performance tuning but at different abstraction levels; PerformanceProfile is higher-level and may generate Tuned profiles underneath.
- **Tuned** resources are managed by the **cluster-node-tuning-operator**, which runs containerized Tuned daemons as a DaemonSet.
- **RuntimeClass** connects to Pod scheduling — pods reference a RuntimeClass to select a specific container runtime (e.g., kata-containers, crun).
- **Node** objects are fundamental to scheduling, taints/tolerations, labels, and capacity management across the platform.

## Exam-Relevant Points
- The Node API group is core `v1`, not a CRD — it is a built-in Kubernetes resource.
- PerformanceProfile uses API group `performance.openshift.io/v2` (note: **v2**, not v1).
- RuntimeClass is a **manually defined** resource — it is not auto-discovered; users or provisioners must create them.
- The Tuned operator uses containerized daemons on each node to apply sysctls and custom tuning — the operator translates high-level Tuned CRs into daemon-understandable format.
- Know the distinction: **Tuned** = the rule collection CRD; **Profile** = the per-node specification resource generated from Tuned rules.

