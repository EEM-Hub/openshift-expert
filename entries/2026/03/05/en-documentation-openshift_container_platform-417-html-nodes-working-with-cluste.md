---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/working-with-clusters
source: sources/en-documentation-openshift_container_platform-417-html-nodes-working-with-cluste.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:58

## Overview

This page covers cluster-level operational tasks in OpenShift Container Platform 4.17, including viewing system events, estimating pod capacity with the Cluster Capacity Tool, setting resource limits and quotas on nodes, removing pods with the descheduler, configuring CPU frequency via CPU manager policies, enabling Topology Manager for NUMA-aware resource alignment, managing Resource Quotas across projects, and using pod priority/preemption to control scheduling order.

## Key Concepts

- **Events** are resource-agnostic records of what happens to API objects in a cluster; they have types (Normal, Warning) and reasons (Scheduled, FailedMount, BackOff, etc.)
- **Cluster Capacity Tool** simulates scheduling decisions to estimate how many instances of a given pod can fit before resources are exhausted; it is a rough estimation that doesn't account for affinity/selection constraints perfectly
- **Limit Ranges** set minimum/maximum constraints on CPU, memory, and storage for pods, containers, images, image streams, and PVCs at the project level
- **Descheduler** evicts pods so they can be rescheduled on more appropriate nodes; it uses profiles (AffinityAndTaints, TopologyAndDuplicates, LifecycleAndUtilization, SoftTopologyAndDuplicates, EvictPodsWithLocalStorage, EvictPodsWithPVC) and never evicts static/mirror/stand-alone pods or those in openshift-*/kube-system namespaces
- **CPU Manager** has two policies: `none` (default, shared CFS quota) and `static` (grants exclusive CPUs to Guaranteed QoS pods with integer CPU requests)
- **Topology Manager** aligns CPU, device, and other resource allocations to NUMA nodes; policies: `none`, `best-effort`, `restricted`, `single-numa-node`; scopes: `container` (default) or `pod`
- **Resource Quotas** enforce aggregate resource consumption limits per project (compute, storage, object counts); `ClusterResourceQuota` applies quotas across multiple projects selected by annotation or label
- **Pod Priority and Preemption** — higher-priority pods can evict lower-priority ones; controlled via PriorityClass objects; preemption respects PodDisruptionBudgets (not guaranteed)

## Commands and Syntax

```bash
# View events
oc get events [-n <project>]

# Cluster Capacity Tool (CLI via podman)
podman run -v $HOME/.kube:/kube:Z -v $(pwd):/cc:Z ose-cluster-capacity \
  /bin/cluster-capacity --kubeconfig /kube/config --podspec /cc/pod.yaml --verbose

# Check job logs for capacity results
oc logs jobs/cluster-capacity-job

# Create a LimitRange
oc create -f <limit-range>.yaml

# View limits in a project
oc describe limits <limit-range-name>

# Descheduler — enable via KubeDescheduler object in openshift-kube-descheduler-operator namespace
# Set spec.profileCustomizations.devEnableEvictionsInBackground: true for background evictions

# Enable CPU Manager static policy (via KubeletConfig)
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: cpumanager-enabled
spec:
  machineConfigPoolSelector:
    matchLabels:
      custom-kubelet: cpumanager-enabled
  kubeletConfig:
    cpuManagerPolicy: static
    cpuManagerReconcilePeriod: 5s

# Label worker MachineConfigPool
oc label machineconfigpool worker custom-kubelet=cpumanager-enabled

# Topology Manager (via KubeletConfig)
kubeletConfig:
  topologyManagerPolicy: single-numa-node
  topologyManagerScope: pod

# Create ResourceQuota
oc create -f <resource-quota>.yaml
oc create quota <name> --hard=count/<resource>.<group>=<quota>,count/<resource>.<group>=<quota>

# View quotas
oc get resourcequota
oc describe resourcequota <name>

# ClusterResourceQuota
oc create clusterresourcequota <name> --project-annotation-selector=<key>=<value> --hard=<resource>=<limit>
oc create clusterresourcequota <name> --project-label-selector=<key>=<value> --hard=<resource>=<limit>

# View applied cluster quotas in a project
oc describe AppliedClusterResourceQuota

# Create PriorityClass
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
preemptionPolicy: PreemptLowerPriority  # or Never
globalDefault: false
description: "..."

# Reference in pod spec
spec:
  priorityClassName: high-priority
```

## Relationships

- **Events** connect to troubleshooting across all resource types (pods, nodes, volumes, deployments, services, HPA, PVs)
- **Cluster Capacity Tool** relates to resource requests/limits, scheduling, taints/tolerations, and node selectors
- **LimitRanges** work within projects and complement ResourceQuotas; quotas set aggregate limits while LimitRanges set per-object constraints
- **Descheduler** interacts with pod affinity/anti-affinity, node taints, topology spread constraints, resource utilization, and PodDisruptionBudgets
- **CPU Manager** relates to QoS classes (Guaranteed pods), kubelet configuration via MachineConfigPool, and is a prerequisite topic for Topology Manager
- **Topology Manager** builds on CPU Manager and device plugins for NUMA-aware scheduling
- **ResourceQuota** ties to projects/namespaces, LimitRanges, and object counts (pods, services, secrets, configmaps, PVCs, etc.)
- **Priority/Preemption** connects to the scheduler, PodDisruptionBudgets, and QoS-based eviction policies

## Exam-Relevant Points

- `oc get events -n <project>` is the CLI command to view events; the console path is **Home → Events**
- The Cluster Capacity Tool provides an **estimate** — it does not guarantee exact pod placement
- **LimitRange** types: `Container` (default CPU/memory), `Pod` (aggregate across containers), `Image` (max image size), `ImageStream` (max images/tags), `PersistentVolumeClaim` (min/max storage)
- Default container limits in a LimitRange apply automatically when pods don't specify their own
- The descheduler **does not** schedule replacement pods — the scheduler does that; it only evicts
- Descheduler cannot evict pods in `openshift-*` or `kube-system` namespaces, static pods, mirror pods, stand-alone pods (no owning controller), or DaemonSet pods
- CPU Manager `static` policy requires **Guaranteed QoS** (requests = limits) with **integer CPU** values; fractional CPU pods fall back to the shared pool
- Topology Manager `single-numa-node` is the strictest policy — rejects pods that can't fit on one NUMA node
- ResourceQuota can limit both compute resources (cpu, memory) and object counts (pods, services, secrets, configmaps, replicationcontrollers, resourcequotas, PVCs)
- **Quota scopes**: `Terminating`, `NotTerminating`, `BestEffort`, `NotBestEffort` — restrict which pods the quota applies to
- A `ClusterResourceQuota` selects projects via annotation (`openshift.io/requester`) or labels, and quotas are distributed across matching projects
- PriorityClass values: higher number = higher priority; `globalDefault: true` sets the default for pods without a specified class
- `preemptionPolicy: Never` creates high-priority pods that queue instead of evicting others
- Pods with priority < 0 can be created but are never scheduled ahead of zero-priority pods in the queue

