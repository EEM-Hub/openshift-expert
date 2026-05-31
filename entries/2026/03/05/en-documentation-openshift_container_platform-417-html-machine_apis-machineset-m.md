---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/machineset-machine-openshift-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-machineset-m.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:04

## Overview
The MachineSet resource (`machine.openshift.io/v1beta1`) is an OpenShift Machine API object that ensures a specified number of machine replicas are running at any given time. It functions similarly to a Kubernetes ReplicaSet but for machines (nodes) rather than pods, providing declarative management of compute capacity in an OpenShift cluster.

## Key Concepts
- **MachineSet** ensures a desired replica count of machines is maintained — it creates or deletes machines to match `.spec.replicas`
- **Compatibility Level 2**: Stable within a major release for a minimum of 9 months or 3 minor releases (whichever is longer)
- **DeletePolicy**: Controls which machines are removed when scaling down — valid values: `Random` (default), `Newest`, `Oldest`
- **MinReadySeconds**: Minimum seconds a new machine must be ready before it counts as available (default: 0)
- **Replicas**: Defaults to 1; pointer type distinguishes explicit zero from unspecified
- **Selector**: Label query that must match the machine template's labels — uses `matchLabels` and/or `matchExpressions` (ANDed)
- **LifecycleHooks**: Allow pausing operations at predefined points in the machine lifecycle
  - **preDrain**: Prevents draining and blocks further lifecycle events including termination
  - **preTerminate**: Prevents termination; actioned after the machine has been drained
  - Each hook requires `name` and `owner` fields
- **Taints**: Applied additively to corresponding Nodes; actively reconciled by the machine controller (re-applied if manually removed), but the controller won't remove other taints
- **ProviderSpec**: Inlined, serialized provider-specific configuration for node creation (e.g., AWS instance type, Azure VM size)
- **ProviderID**: Must match the provider ID on the corresponding Node object; used by cluster autoscaler

## Commands and Syntax

**API Endpoints:**
```
# List all MachineSets across namespaces
GET /apis/machine.openshift.io/v1beta1/machinesets

# CRUD within a namespace
GET    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinesets
POST   /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinesets
DELETE /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinesets

# Single MachineSet operations
GET    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinesets/{name}
PUT    /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinesets/{name}
PATCH  /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinesets/{name}
DELETE /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinesets/{name}

# Scale sub-resource
GET/PUT/PATCH .../machinesets/{name}/scale

# Status sub-resource
GET/PUT/PATCH .../machinesets/{name}/status
```

**Status fields:**
| Field | Meaning |
|-------|---------|
| `replicas` | Most recently observed number of replicas |
| `readyReplicas` | Machines whose corresponding Node is "Ready" |
| `availableReplicas` | Ready for at least `minReadySeconds` |
| `fullyLabeledReplicas` | Replicas with labels matching the template |
| `observedGeneration` | Generation of the most recently observed MachineSet |
| `errorReason` / `errorMessage` | Set for terminal (non-transient) problems requiring manual intervention |

## Relationships
- **Machine**: MachineSet creates and manages Machine objects (similar to ReplicaSet → Pod relationship)
- **Node**: Each Machine corresponds to a Kubernetes Node; labels/annotations/taints from the template propagate to the Node
- **Cluster Autoscaler**: Uses `providerID` to correlate machines with nodes and identify unregistered machines for cleanup
- **MachineDeployment**: Typically owns MachineSets (analogous to Deployment → ReplicaSet)
- **ProviderSpec**: Links to cloud-provider-specific machine configurations (AWS, Azure, GCP, vSphere, etc.)
- **Namespace**: MachineSets are namespaced resources (typically in `openshift-machine-api`)

## Exam-Relevant Points
- MachineSet default `replicas` is **1**, default `deletePolicy` is **Random**
- The selector **must match** the machine template's labels — a mismatch will cause issues
- Lifecycle hooks have two phases: **preDrain** (blocks drain + termination) and **preTerminate** (blocks termination only, runs after drain)
- Taints on MachineSets are **additive** and **actively reconciled** — the controller will re-apply them if removed manually
- The `errorReason`/`errorMessage` fields are for **terminal errors only** (invalid spec, misconfigured controller), not transient issues
- MachineSet has a dedicated `/scale` sub-resource for scaling operations
- API group is `machine.openshift.io/v1beta1` — this is OpenShift-specific, not upstream Kubernetes

