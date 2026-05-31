---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/scheduler-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-scheduler-con.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:55



## Overview

The Scheduler resource (`config.openshift.io/v1`) is a cluster-wide singleton configuration object (canonical name: `cluster`) that controls the Kubernetes scheduler's behavior and pod placement decisions in OpenShift Container Platform. It allows administrators to set default node selectors, control master node schedulability, choose scheduling profiles, and (historically) define custom scheduling policies.

## Key Concepts

- **Singleton resource**: The canonical name is always `cluster` — there is only one Scheduler config per cluster.
- **Compatibility Level 1**: Stable within a major release for at least 12 months or 3 minor releases.
- **`defaultNodeSelector`**: A cluster-wide key=value selector string (e.g., `"type=user-node,region=east"`) applied to all pods in all namespaces. Creates an intersection with any existing nodeSelectors on pods. Namespace-level annotation `openshift.io/node-selector` takes precedence over this default.
- **`mastersSchedulable`**: Boolean (default `false`). When `true`, workload pods can be scheduled on control plane (master) nodes. Use with extreme caution to avoid impacting critical control plane components.
- **`profile`**: Selects a scheduling profile. Valid values:
  - `LowNodeUtilization` (default) — spreads pods across nodes
  - `HighNodeUtilization` — packs pods onto fewer nodes
  - `NoScoring` — skips scoring plugins for faster scheduling
- **`policy`** (DEPRECATED): Reference to a ConfigMap in `openshift-config` namespace containing custom predicates and priorities. Will be removed in a future release; replaced by scheduling profiles.

## Commands and Syntax

```bash
# Read the cluster scheduler config
oc get scheduler cluster -o yaml

# Edit the scheduler config
oc edit scheduler cluster

# Set default node selector
oc patch scheduler cluster --type=merge -p '{"spec":{"defaultNodeSelector":"type=user-node,region=east"}}'

# Make masters schedulable
oc patch scheduler cluster --type=merge -p '{"spec":{"mastersSchedulable":true}}'

# Set scheduling profile
oc patch scheduler cluster --type=merge -p '{"spec":{"profile":"HighNodeUtilization"}}'
```

**API endpoints:**
- `GET/POST/DELETE /apis/config.openshift.io/v1/schedulers`
- `GET/PUT/PATCH/DELETE /apis/config.openshift.io/v1/schedulers/{name}`
- `GET/PUT/PATCH /apis/config.openshift.io/v1/schedulers/{name}/status`

## Relationships

- **Node Selectors & Projects**: `defaultNodeSelector` interacts with the `openshift.io/node-selector` annotation on namespaces/projects — the namespace annotation wins when both are set.
- **Control Plane / Infrastructure**: `mastersSchedulable` relates to control plane node topology and infrastructure node configuration.
- **Scheduling Profiles**: Relates to Kubernetes `KubeSchedulerConfiguration` — OpenShift abstracts this into three named profiles.
- **ConfigMaps in openshift-config**: The deprecated `policy` field references a ConfigMap in the `openshift-config` namespace.

## Exam-Relevant Points

- The Scheduler resource name is always `cluster` — it is a singleton.
- `defaultNodeSelector` creates an **intersection** with existing pod nodeSelectors (it constrains further, doesn't replace).
- Namespace-level `openshift.io/node-selector` annotation **overrides** the cluster-wide `defaultNodeSelector`.
- `mastersSchedulable` defaults to **false** — master nodes do not run workload pods by default.
- The three scheduling profiles are: **LowNodeUtilization** (default, spreads), **HighNodeUtilization** (bins/packs), **NoScoring** (faster, skips scoring).
- The `policy` field (ConfigMap-based scheduler policy) is **deprecated** — know that profiles replaced it.
- The ConfigMap for the deprecated policy must reside in the **openshift-config** namespace.

