---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis/runtimeclass-node-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-node_apis-runtimeclass-no.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:53



## Overview
RuntimeClass is a Kubernetes API resource (`node.k8s.io/v1`) that defines a class of container runtime supported in an OpenShift/Kubernetes cluster. It allows administrators to configure which container runtime handles pods of a given class, with the Kubelet resolving the `runtimeClassName` reference before running a pod. RuntimeClasses are manually defined by users or cluster provisioners and referenced in PodSpecs.

## Key Concepts
- **RuntimeClass** is a cluster-scoped resource (no namespace) at API group `node.k8s.io/v1`
- The only **required field** is `handler` — a string specifying the underlying runtime and CRI configuration (e.g., `runc`)
- The `handler` must be **lowercase**, conform to **DNS Label (RFC 1123)** rules, and is **immutable** once set
- It is assumed that **all handlers are available on every node** and handlers with the same name are equivalent across nodes
- **Overhead** (`overhead.podFixed`): defines fixed resource overhead associated with running a pod using this runtime class (expressed as Quantity)
- **Scheduling** constraints:
  - `scheduling.nodeSelector`: labels that must be present on nodes supporting this RuntimeClass; merged with the pod's existing `nodeSelector` (conflicts cause admission rejection)
  - `scheduling.tolerations`: appended (excluding duplicates) to pods during admission, effectively unioning tolerated nodes between the pod and the RuntimeClass

## Commands and Syntax
API endpoints for RuntimeClass management:

```
# List or create RuntimeClasses
GET/POST /apis/node.k8s.io/v1/runtimeclasses

# Delete collection
DELETE /apis/node.k8s.io/v1/runtimeclasses

# Operate on a specific RuntimeClass
GET/PUT/PATCH/DELETE /apis/node.k8s.io/v1/runtimeclasses/{name}

# Watch (deprecated — use 'watch' parameter on list instead)
GET /apis/node.k8s.io/v1/watch/runtimeclasses
GET /apis/node.k8s.io/v1/watch/runtimeclasses/{name}
```

Common parameters: `dryRun` (set to `All` for dry-run), `fieldValidation` (`Ignore`, `Warn`, `Strict`).

## Relationships
- **PodSpec**: Pods reference a RuntimeClass via `runtimeClassName` field
- **Kubelet**: Resolves the RuntimeClassName before running the pod
- **CRI (Container Runtime Interface)**: The `handler` value maps to a CRI configuration on the node
- **Scheduling/Node Affinity**: `scheduling.nodeSelector` and `tolerations` interact with the Kubernetes scheduler and node taints
- **Resource Management**: `overhead.podFixed` affects resource accounting and quota calculations

## Exam-Relevant Points
- RuntimeClass is at API version `node.k8s.io/v1` — know the full API group
- The `handler` field is **required**, **immutable**, and must be **lowercase DNS label**
- `scheduling.nodeSelector` is **merged** with the pod's nodeSelector; conflicts cause **admission rejection**
- `scheduling.tolerations` are **appended** (not replaced) to the pod's tolerations during admission
- `overhead.podFixed` represents resource overhead — impacts resource accounting for pods using that runtime
- The watch endpoints are **deprecated** in favor of using the `watch` query parameter on list operations
- `fieldValidation` default changed at v1.23: prior was `Ignore`, v1.23+ default is `Warn`

