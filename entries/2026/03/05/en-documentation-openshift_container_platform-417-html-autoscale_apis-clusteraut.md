---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/autoscale_apis/clusterautoscaler-autoscaling-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-autoscale_apis-clusteraut.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:27



## Overview

The ClusterAutoscaler is an OpenShift-specific custom resource (`autoscaling.openshift.io/v1`) that configures cluster-level autoscaling behavior. It controls how the cluster autoscaler scales node groups up and down, sets resource limits (cores, memory, GPUs, total nodes), and configures scale-down policies. It is a cluster-scoped (non-namespaced) singleton resource.

## Key Concepts

- **ClusterAutoscaler** is a cluster-scoped resource — there is only one per cluster, not per namespace.
- **API Group**: `autoscaling.openshift.io/v1` (OpenShift-specific, not upstream Kubernetes).
- **balanceSimilarNodeGroups**: Keeps node groups with the same instance type and labels at balanced sizes.
- **balancingIgnoredLabels**: Labels the autoscaler should ignore when determining node group similarity (e.g., `topology.ebs.csi.aws.com/zone`).
- **Expanders** control how the autoscaler chooses which node group to scale out:
  - **LeastWaste** — minimizes idle CPU (then memory) after scale-up.
  - **Priority** — user-assigned priority ranking.
  - **Random** — random selection (default).
  - Expanders can be ordered; output of one feeds into the next (e.g., `[LeastWaste, Random]`).
- **resourceLimits** constrain total cluster resources:
  - `cores` — min/max CPU cores cluster-wide.
  - `memory` — min/max GiB of memory cluster-wide.
  - `gpus` — min/max per GPU type (identified by `cluster-api/accelerator` node label).
  - `maxNodesTotal` — absolute cap on total nodes across all node groups.
- **scaleDown** configuration:
  - `enabled` (required) — whether scale-down is active.
  - `delayAfterAdd` — cooldown after scale-up before scale-down evaluation resumes.
  - `delayAfterDelete` — cooldown after node deletion (defaults to scan-interval).
  - `delayAfterFailure` — cooldown after a failed scale-down attempt.
  - `unneededTime` — how long a node must be unneeded before eligible for removal.
  - `utilizationThreshold` — requested resources / capacity ratio below which a node is considered for scale-down.
- **skipNodesWithLocalStorage**: If true (default), never delete nodes with pods using EmptyDir or HostPath.
- **ignoreDaemonsetsUtilization**: If true, DaemonSet pod resource usage is excluded from scale-down calculations (default: false).
- **podPriorityThreshold**: Pods below this priority won't trigger scale-up ("best-effort" pods).
- **maxNodeProvisionTime**: Maximum time to wait for a node to become ready.
- **maxPodGracePeriod**: Grace period given to pods before scale-down eviction.
- **logVerbosity**: Default 1; level 4 for debugging, level 6 for near-complete logging. Overrides `CLUSTER_AUTOSCALER_VERBOSITY` env var.

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET    /apis/autoscaling.openshift.io/v1/clusterautoscalers
POST   /apis/autoscaling.openshift.io/v1/clusterautoscalers
DELETE /apis/autoscaling.openshift.io/v1/clusterautoscalers

# Individual resource
GET    /apis/autoscaling.openshift.io/v1/clusterautoscalers/{name}
PUT    /apis/autoscaling.openshift.io/v1/clusterautoscalers/{name}
PATCH  /apis/autoscaling.openshift.io/v1/clusterautoscalers/{name}
DELETE /apis/autoscaling.openshift.io/v1/clusterautoscalers/{name}

# Status subresource
GET    /apis/autoscaling.openshift.io/v1/clusterautoscalers/{name}/status
PUT    /apis/autoscaling.openshift.io/v1/clusterautoscalers/{name}/status
PATCH  /apis/autoscaling.openshift.io/v1/clusterautoscalers/{name}/status
```

**fieldValidation** parameter accepts: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict`.

## Relationships

- **MachineAutoscaler** — works alongside ClusterAutoscaler; defines per-MachineSet min/max replicas. ClusterAutoscaler sets cluster-wide policy, MachineAutoscaler sets per-node-group bounds.
- **MachineSets** — the node groups that the autoscaler scales.
- **Pod Priority and Preemption** — `podPriorityThreshold` integrates with Kubernetes pod priority classes.
- **DaemonSets** — `ignoreDaemonsetsUtilization` affects how DaemonSet resource usage factors into scale-down decisions.
- **Cluster API / Machine API** — GPU type matching uses the `cluster-api/accelerator` label on nodes.

## Exam-Relevant Points

- ClusterAutoscaler uses API group `autoscaling.openshift.io/v1` — distinct from upstream Kubernetes HPA/VPA autoscaling APIs.
- Default expander is **Random**; available options are LeastWaste, Priority, Random.
- `scaleDown.enabled` is the only **required** field under `.spec.scaleDown`.
- `cores` and `memory` resource limits require both `min` and `max` (both required fields).
- GPU limits require `type`, `min`, and `max` — the `type` matches the `cluster-api/accelerator` label value on nodes.
- `skipNodesWithLocalStorage` defaults to **true** — nodes with EmptyDir/HostPath pods are protected by default.
- `ignoreDaemonsetsUtilization` defaults to **false**.
- `maxNodesTotal` is the hard cap on cluster node count across all node groups.
- The ClusterAutoscaler is cluster-scoped (no namespace), and only one instance is expected per cluster.

