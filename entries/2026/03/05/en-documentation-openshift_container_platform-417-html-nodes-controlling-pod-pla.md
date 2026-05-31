---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/controlling-pod-placement-onto-nodes-scheduling
source: sources/en-documentation-openshift_container_platform-417-html-nodes-controlling-pod-pla.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:54

## Overview

This page covers the mechanisms for controlling pod placement onto nodes in OpenShift Container Platform 4.17. It describes the default scheduler's three-step process (filter, prioritize, select) and the advanced scheduling features: scheduler profiles, pod affinity/anti-affinity, node affinity, node selectors, taints and tolerations, and node overcommitment.

## Key Concepts

- **Default scheduler** operates in 3 steps: (1) filter nodes using predicates, (2) prioritize using scoring functions (0–10 scale, multiplied by weight), (3) select highest-scoring node (random tiebreaker)
- **Scheduler profiles** — three available:
  - `LowNodeUtilization` — spreads pods evenly across nodes (default)
  - `HighNodeUtilization` — packs pods onto fewest nodes possible (risk: all replicas on one node)
  - `NoScoring` — disables scoring for fastest scheduling, may sacrifice optimal placement
- **Pod affinity** — schedule a pod on the same node/zone as pods matching a label selector
- **Pod anti-affinity** — avoid scheduling a pod on the same node/zone as pods matching a label selector
- **Two rule types**: `requiredDuringSchedulingIgnoredDuringExecution` (hard) and `preferredDuringSchedulingIgnoredDuringExecution` (soft)
- **Preferred rules** use a `weight` (1–100); highest total weight wins
- **Label selector operators**: `In`, `NotIn`, `Exists`, `DoesNotExist`
- **topologyKey** defines the scope (e.g., `kubernetes.io/hostname` for node-level, `topology.kubernetes.io/zone` for zone-level)
- If labels change at runtime so affinity rules are no longer met, the pod **continues running** on its current node
- You **cannot** add affinity directly to an already-scheduled pod
- Administrators can define arbitrary topological levels via node labels (region/zone/rack)

## Commands and Syntax

**Configure scheduler profile:**
```bash
oc edit scheduler cluster
```
```yaml
apiVersion: config.openshift.io/v1
kind: Scheduler
metadata:
  name: cluster
spec:
  mastersSchedulable: false
  profile: HighNodeUtilization  # LowNodeUtilization | HighNodeUtilization | NoScoring
```

**Pod affinity (required):**
```yaml
spec:
  affinity:
    podAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
          - key: security
            operator: In
            values:
            - S1
        topologyKey: topology.kubernetes.io/zone
```

**Pod anti-affinity (preferred):**
```yaml
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
            - key: security
              operator: In
              values:
              - S2
          topologyKey: kubernetes.io/hostname
```

**Create pods:**
```bash
oc create -f <pod-spec>.yaml
```

## Relationships

- **Scheduler profiles** are configured via the cluster-level `Scheduler` object (`config.openshift.io/v1`)
- Works alongside **node affinity**, **node selectors**, **taints and tolerations**, and **node overcommitment** as complementary placement controls
- **topologyKey** relies on **Kubernetes built-in node labels** (e.g., `kubernetes.io/hostname`, `topology.kubernetes.io/zone`)
- Pod priority and preemption settings interact with affinity — high-priority pods may not find valid placements if affinity constraints are too strict
- `HighNodeUtilization` profile directly affects `ReplicaSet` behavior by packing replicas onto the same node

## Exam-Relevant Points

- The default scheduler profile is `LowNodeUtilization` — it spreads pods across nodes
- Three scheduler profiles: `LowNodeUtilization`, `HighNodeUtilization`, `NoScoring`
- Scheduler profile is set on the `Scheduler` object named `cluster` via `spec.profile`
- Requires `cluster-admin` role to configure scheduler profiles
- `requiredDuringSchedulingIgnoredDuringExecution` = hard requirement; `preferredDuringSchedulingIgnoredDuringExecution` = soft preference
- "IgnoredDuringExecution" means pods are **not evicted** if labels change after scheduling
- `topologyKey` is mandatory for affinity/anti-affinity rules
- `weight` values range from 1–100 for preferred rules
- `HighNodeUtilization` warning: all pods of a ReplicaSet may land on the same node
- `NoScoring` trades scheduling quality for speed
- Affinity/anti-affinity label selector operators: `In`, `NotIn`, `Exists`, `DoesNotExist`
- The scheduler creates pod-to-node **bindings** via the master API

