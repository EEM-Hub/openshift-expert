---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/policy_apis/poddisruptionbudget-policy-v1
source: sources/en-documentation-openshift_container_platform-417-html-policy_apis-poddisruption.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:25



## Overview

PodDisruptionBudget (PDB) is a `policy/v1` API resource in OpenShift Container Platform that defines the maximum disruption allowed for a collection of pods during voluntary evictions (such as node drains, upgrades, or scaling operations). It ensures application availability by limiting how many pods matching a label selector can be simultaneously unavailable.

## Key Concepts

- **PDB controls voluntary disruptions only** — it governs evictions, not involuntary disruptions like hardware failures
- **`minAvailable`** — minimum number/percentage of pods that must remain available after an eviction; setting to "100%" prevents all voluntary evictions
- **`maxUnavailable`** — maximum number/percentage of pods that can be unavailable after an eviction; setting to 0 prevents all voluntary evictions
- **`minAvailable` and `maxUnavailable` are mutually exclusive** — you can only set one
- **`selector`** — label selector targeting the pods protected by the PDB; a null selector matches no pods; an empty `{}` selector matches all pods in the namespace
- **`unhealthyPodEvictionPolicy`** (beta field) — controls when unhealthy pods can be evicted:
  - `IfHealthyBudget` (default): unhealthy running pods can only be evicted if the app is not already disrupted (`currentHealthy >= desiredHealthy`)
  - `AlwaysAllow`: all unhealthy running pods can be evicted regardless of budget status
- **Values are `IntOrString`** — `minAvailable` and `maxUnavailable` accept either an integer or a percentage string

## Status Fields

- `currentHealthy` — current number of healthy pods
- `desiredHealthy` — minimum desired number of healthy pods
- `disruptionsAllowed` — number of pod disruptions currently permitted
- `expectedPods` — total pods counted by this PDB
- `disruptedPods` — pods whose eviction was processed but not yet observed by the PDB controller
- `conditions` — includes `DisruptionAllowed` condition with reasons: `SyncFailed`, `InsufficientPods`, `SufficientPods`

## Commands and Syntax

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-pdb
spec:
  minAvailable: 2          # or use maxUnavailable: 1
  selector:
    matchLabels:
      app: my-app
  unhealthyPodEvictionPolicy: IfHealthyBudget  # optional
```

API endpoints:
```
# List all PDBs across namespaces
GET /apis/policy/v1/poddisruptionbudgets

# CRUD within a namespace
GET/POST/DELETE /apis/policy/v1/namespaces/{namespace}/poddisruptionbudgets
GET/PUT/PATCH/DELETE /apis/policy/v1/namespaces/{namespace}/poddisruptionbudgets/{name}

# Status subresource
GET/PUT/PATCH /apis/policy/v1/namespaces/{namespace}/poddisruptionbudgets/{name}/status
```

## Relationships

- **Node maintenance / drains** — PDBs are enforced during `oc adm drain`; the drain will block if evicting a pod would violate the PDB
- **Cluster upgrades** — Machine Config Operator and upgrade processes respect PDBs when cordoning and draining nodes
- **Deployments / ReplicaSets** — PDBs typically target the same pods managed by these controllers via label selectors
- **Eviction API** — the eviction subresource (`POST /pods/{name}/eviction`) checks PDB constraints before allowing pod deletion
- **HorizontalPodAutoscaler** — scale-down operations interact with PDB constraints

## Exam-Relevant Points

- PDB API group is `policy/v1` (not `apps` or `core`)
- `minAvailable` and `maxUnavailable` are **mutually exclusive** — specifying both is invalid
- Setting `maxUnavailable: 0` or `minAvailable: 100%` blocks **all** voluntary evictions
- A **null selector** matches no pods; an **empty selector `{}`** matches all pods in the namespace — this distinction matters
- PDBs are **namespaced** resources
- PDBs only affect **voluntary** disruptions (evictions), not involuntary ones (node crashes, OOM kills)
- The `unhealthyPodEvictionPolicy` field defaults to `IfHealthyBudget` behavior when unset
- Status field `disruptionsAllowed` tells you how many more pods can currently be evicted

