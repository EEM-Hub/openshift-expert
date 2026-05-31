---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis/node-v1
source: sources/en-documentation-openshift_container_platform-417-html-node_apis-node-v1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:51



## Overview

This page documents the **Node [v1]** API resource in OpenShift Container Platform 4.17. A Node represents a worker node in Kubernetes, with each node having a unique identifier in etcd. The page covers the full API specification (spec, status, and their sub-fields) and all REST API endpoints for creating, reading, updating, deleting, and watching Node objects.

## Key Concepts

- **Node** is a core v1 API object (`kind: Node`, `apiVersion: v1`) — it is a cluster-scoped resource (not namespaced)
- **`.spec` (NodeSpec)** defines desired attributes:
  - `podCIDR` / `podCIDRs` — IP ranges assigned to the node for Pod networking; `podCIDRs[0]` must match `podCIDR`; at most 1 IPv4 and 1 IPv6 entry
  - `providerID` — cloud provider ID in format `<ProviderName>://<ProviderSpecificNodeID>`
  - `taints` — array of taints that affect pod scheduling
  - `unschedulable` — boolean controlling whether new pods can be scheduled (default: schedulable)
  - `configSource` — **deprecated since Kubernetes 1.22** (dynamic kubelet configuration via ConfigMap)
- **Taints** have three required/key fields:
  - `key` (required), `value` (optional), `effect` (required)
  - Valid effects: **NoSchedule**, **PreferNoSchedule**, **NoExecute**
  - `NoSchedule` — hard block on scheduling; existing pods stay
  - `PreferNoSchedule` — soft preference to avoid scheduling
  - `NoExecute` — evicts already-running pods that don't tolerate the taint
  - `timeAdded` — only written for NoExecute taints
- **`.status` (NodeStatus)** reports observed state:
  - `addresses[]` — node addresses (types: Hostname, ExternalIP, InternalIP); can change during node lifetime
  - `allocatable` — resources available for scheduling (defaults to capacity)
  - `capacity` — total resources on the node
  - `conditions[]` — observed conditions (required: `type`, `status`); status is True/False/Unknown
  - `nodeInfo` — system identification: machineID, systemUUID, bootID, kernelVersion, osImage, containerRuntimeVersion, kubeletVersion, kubeProxyVersion, operatingSystem, architecture
  - `images[]` — container images present on the node (names, sizeBytes)
  - `phase` — **deprecated/never populated**; values were Pending, Running, Terminated
  - `runtimeHandlers[]` — available container runtime handlers with feature flags (e.g., `recursiveReadOnlyMounts`)
  - `volumesAttached[]` — volumes attached to the node (name, devicePath)
  - `volumesInUse` — mounted volumes currently in use
  - `daemonEndpoints.kubeletEndpoint.Port` — kubelet listening port

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods | Purpose |
|----------|---------|---------|
| `/api/v1/nodes` | GET, POST, DELETE | List/create/delete-collection of nodes |
| `/api/v1/nodes/{name}` | GET, PUT, PATCH, DELETE | CRUD on a specific node |
| `/api/v1/nodes/{name}/status` | GET, PUT, PATCH | Read/update node status subresource |
| `/api/v1/watch/nodes` | GET | Watch node changes (deprecated — use `?watch=true` parameter instead) |

**Common query parameters:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject unknown/duplicate fields)

**kubectl equivalents:**
```bash
oc get nodes                          # list nodes
oc get node <name> -o yaml            # read specific node
oc describe node <name>               # detailed node info
oc adm taint nodes <name> key=value:NoSchedule   # add taint
oc adm cordon <name>                  # set unschedulable=true
oc adm uncordon <name>                # set unschedulable=false
```

## Relationships

- **Taints ↔ Tolerations**: Taints on nodes work with tolerations on pods to control scheduling
- **Node ↔ Pod CIDR**: The node's `podCIDR`/`podCIDRs` fields connect to cluster networking (CNI plugin, cluster network operator)
- **Node conditions** are monitored by the **Node Controller** which manages node lifecycle and triggers pod eviction on `NotReady`
- **Capacity/Allocatable** ties into the **scheduler** for resource-based placement decisions
- **`configSource`** (deprecated) was the dynamic kubelet configuration mechanism — replaced by `KubeletConfiguration` file-based config
- **RuntimeHandlers** connect to **RuntimeClass** objects for selecting container runtimes (e.g., kata containers)
- **Volumes attached/in use** connects to the **CSI** and persistent volume subsystem

## Exam-Relevant Points

- The three taint effects and their behaviors: **NoSchedule** (hard block, existing pods stay), **PreferNoSchedule** (soft, scheduler tries to avoid), **NoExecute** (evicts non-tolerating pods)
- `unschedulable: true` is what `oc adm cordon` sets — it only prevents *new* scheduling, doesn't evict existing pods
- `podCIDRs` can contain at most 1 IPv4 and 1 IPv6 value (dual-stack support)
- Node addresses have types: **Hostname**, **ExternalIP**, **InternalIP**
- Node condition status values: **True**, **False**, **Unknown**
- `nodeInfo` includes `containerRuntimeVersion` (e.g., `containerd://1.4.2`), `kubeletVersion`, `osImage`, `architecture`
- `allocatable` defaults to `capacity` — the difference represents resources reserved for system daemons
- Node `phase` field is **deprecated and never populated** — use `conditions` instead
- Dynamic kubelet configuration via `configSource` is **deprecated since 1.22**
- Node is a **cluster-scoped** resource under API group core/v1 (`/api/v1/nodes`)
- The `watch` endpoints are deprecated in favor of using the `?watch=true` query parameter on list operations

