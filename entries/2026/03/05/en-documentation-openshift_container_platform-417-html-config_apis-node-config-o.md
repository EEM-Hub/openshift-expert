---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/node-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-node-config-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:53



## Overview
The `Node` resource (`config.openshift.io/v1`) is a cluster-wide configuration object that holds node-specific feature settings in OpenShift Container Platform. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases. The `spec` field is required.

## Key Concepts
- **Node config resource** is a *cluster-scoped* singleton that controls node-wide behavior — distinct from individual Kubernetes `Node` objects
- **`cgroupMode`** (`spec.cgroupMode`): Determines the cgroups version (v1 or v2) used on cluster nodes
- **`workerLatencyProfile`** (`spec.workerLatencyProfile`): Controls how fast the kubelet updates node status and how the cluster reacts to latency (useful for edge/remote worker scenarios)
- **Compatibility Level 1**: Stable API guaranteed for 12 months or 3 minor releases
- The resource has a `spec` (user-settable) and `status` (observed values) split, following standard Kubernetes conventions

## Commands and Syntax
```yaml
apiVersion: config.openshift.io/v1
kind: Node
metadata:
  name: cluster
spec:
  cgroupMode: "v2"              # or "v1"
  workerLatencyProfile: "Default" # or "MediumUpdateAverageReaction", "LowUpdateSlowReaction"
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/config.openshift.io/v1/nodes` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/config.openshift.io/v1/nodes/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/config.openshift.io/v1/nodes/{name}/status` | GET, PUT, PATCH |

```bash
# Read the cluster Node config
oc get node.config.openshift.io cluster -o yaml

# Set cgroup mode
oc patch node.config.openshift.io cluster --type merge -p '{"spec":{"cgroupMode":"v2"}}'

# Set worker latency profile
oc patch node.config.openshift.io cluster --type merge -p '{"spec":{"workerLatencyProfile":"MediumUpdateAverageReaction"}}'
```

## Relationships
- **MachineConfigOperator / KubeletConfig**: Changes to `cgroupMode` affect how the MCO configures nodes; relates to `KubeletConfig` custom resources
- **Worker Latency Profiles**: Connects to kubelet `--node-status-update-frequency` and controller-manager `--node-monitor-grace-period` settings
- **Infrastructure / Cluster Config APIs**: Part of the `config.openshift.io/v1` API group alongside `Infrastructure`, `Scheduler`, `Proxy`, and other cluster-wide config objects
- **Edge/Remote Worker nodes**: `workerLatencyProfile` is specifically relevant for clusters with high-latency worker nodes

## Exam-Relevant Points
- The Node config resource name is always `cluster` (singleton pattern for cluster-scoped config objects)
- `cgroupMode` controls whether nodes use cgroups v1 or v2 — changing this requires node reboots
- `workerLatencyProfile` has three values: `Default`, `MediumUpdateAverageReaction`, and `LowUpdateSlowReaction` — each progressively tolerates higher network latency between workers and control plane
- The API group is `config.openshift.io/v1`, not the core Kubernetes `v1` Node resource — these are different objects
- `spec` is the only required field on the resource
- This is a Compatibility Level 1 API (stable, production-grade)

