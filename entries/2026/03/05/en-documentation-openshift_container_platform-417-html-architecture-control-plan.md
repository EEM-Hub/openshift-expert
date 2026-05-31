---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/architecture/control-plane
source: sources/en-documentation-openshift_container_platform-417-html-architecture-control-plan.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:22

## Overview
The OpenShift Container Platform control plane consists of control plane (master) machines that manage the cluster and its worker nodes. It relies on machine config pools (MCPs) for node configuration management, Operators (both cluster and add-on) for managing cluster functions, and etcd as the persistent data store. The Cluster Version Operator (CVO) and Machine Config Operator coordinate upgrades across the cluster.

## Key Concepts

- **Control plane machines** manage workloads on compute/worker machines; cluster upgrades are driven by the CVO, MCO, and individual Operators
- **Machine Config Pools (MCPs)** group machines by role for unified configuration management; two defaults: `master` and `worker`
- **Custom MCPs** inherit from the worker pool; they can target changes to specific node groups (e.g., `infra`) while still receiving worker pool changes
- **A node can only belong to one MCP** — custom pools take priority over the worker pool based on node labels
- **Configuration drift** occurs when a node's actual config doesn't match its MCP's machine config; the MCD detects this and marks the node `degraded`
- **Degraded nodes** are online and operational but cannot be updated
- **Infra nodes** labeled with the `infra` role running only infra workloads do **not** count toward subscription charges (must also use taints to prevent user workload scheduling)
- **Exactly three control plane nodes** are required for production; bare metal clusters can scale up to five
- **Control plane and node versions must match** (temporary skew allowed during upgrades)
- **kubelet must not be newer than kube-apiserver**; can be up to 1 minor version older (odd OCP versions) or 2 minor versions older (even OCP versions)
- **CRI-O** is the container engine (not Docker); both CRI-O and kubelet run as **systemd services** directly on the host
- **Worker node services**: CRI-O, kubelet, service proxy, runC/crun container runtime
- **Kubernetes control plane components**: API server, etcd, controller manager, scheduler
- **OpenShift-specific control plane components**: OpenShift API server, OpenShift controller manager, OpenShift OAuth API server, OpenShift OAuth server
- **Two Operator management systems**: Cluster Operators (managed by CVO, installed by default) and add-on Operators (managed by OLM, optional)
- **OLM does not manage cluster Operators** — those are managed by the CVO
- **OperatorHub** catalog sources: Red Hat Operators, certified Operators, community Operators, and custom catalogs
- **etcd** is a consistent, distributed key-value store; the primary data store for Kubernetes; requires fast, low-latency I/O

## Commands and Syntax

No direct CLI commands in this page, but key administrative references:

- View Cluster Operators: **Administration → Cluster Settings** in the web console
- `ClusterOperator` objects represent each cluster Operator
- `installer-*` and `revision-pruner-*` pods run as root, writing to `/etc/kubernetes` in namespaces:
  - `openshift-etcd`
  - `openshift-kube-apiserver`
  - `openshift-kube-controller-manager`
  - `openshift-kube-scheduler`

## Relationships

- **MCO ↔ MCPs**: MCO manages MCPs and facilitates updates; MCD detects configuration drift
- **CVO ↔ Cluster Operators**: CVO manages all default cluster Operators
- **OLM ↔ Add-on Operators**: OLM manages optional Operators installed via OperatorHub
- **etcd ↔ Control Plane**: etcd stores all cluster state; watched by controllers and schedulers
- **Machine API ↔ Compute Machine Sets**: machine sets under `machine-api` namespace control compute machines (distinct from MCPs under MCO namespace)
- **Control Plane Machine Sets**: manage control plane machines on supported cloud providers
- **Operator SDK → Custom Operators → OLM**: developers author Operators, bundle them into custom catalogs

## Exam-Relevant Points

1. **Default MCPs are `master` and `worker`** — custom MCPs for control plane are not supported
2. **Custom MCPs inherit from the worker pool** — non-inheriting custom pools are unsupported by the MCO
3. **A node belongs to exactly one MCP** — custom pools take priority over worker pool
4. **Infra nodes don't count toward subscriptions** if properly labeled and tainted
5. **Removing `worker` label without a custom pool makes a node unmanaged** by the MCO
6. **Three control plane nodes required for production** (up to five on bare metal)
7. **kubelet version skew**: up to 1 minor version older for odd OCP releases, up to 2 for even releases
8. **CRI-O is the container engine**, not Docker — runs as a systemd service
9. **Two Operator systems**: CVO for cluster Operators, OLM for add-on Operators — they are separate
10. **etcd requires fast, low-latency I/O** due to high-frequency small writes
11. **Configuration drift** → node marked `degraded` → online but cannot be updated
12. **MCO applies pool updates independently** — pools update in parallel with each other

