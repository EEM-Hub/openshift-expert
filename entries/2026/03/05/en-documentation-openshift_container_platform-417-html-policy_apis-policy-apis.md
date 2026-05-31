---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/policy_apis/policy-apis
source: sources/en-documentation-openshift_container_platform-417-html-policy_apis-policy-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:25

## Overview
This page covers the Policy APIs in OpenShift Container Platform 4.17, specifically the `policy/v1` API group. It introduces two key resources: **Eviction** (used to evict pods from nodes) and **PodDisruptionBudget** (used to limit disruption to collections of pods).

## Key Concepts
- **Eviction (`policy/v1`)**: A subresource of Pod that evicts a pod from its node subject to policies and safety constraints. It is not a standalone resource — it is created by POSTing to the pod's eviction subresource endpoint.
- **PodDisruptionBudget (PDB) (`policy/v1`)**: Defines the maximum disruption allowed for a collection of pods. Used to ensure application availability during voluntary disruptions (e.g., node drains, rolling updates).
- Both resources belong to the `policy/v1` API group (stable/GA).
- Eviction and PDB work together: an eviction request is checked against any applicable PodDisruptionBudget before being honored.

## Commands and Syntax
- **Creating an eviction** (API call):
  ```
  POST /api/v1/namespaces/{namespace}/pods/{pod-name}/eviction
  ```
  The eviction object is posted as the request body to this subresource endpoint.

- **PodDisruptionBudget** is typically created via YAML:
  ```yaml
  apiVersion: policy/v1
  kind: PodDisruptionBudget
  metadata:
    name: my-pdb
  spec:
    minAvailable: 1    # or maxUnavailable: 1
    selector:
      matchLabels:
        app: my-app
  ```

## Relationships
- **Eviction ↔ PodDisruptionBudget**: Eviction requests respect PDB constraints. If evicting a pod would violate the PDB, the eviction is denied.
- **Eviction ↔ Pod**: Eviction is a subresource of Pod, not an independent resource.
- **PDB ↔ Node Drains**: `oc adm drain` uses the eviction API, so PDBs protect pods during node maintenance.
- **PDB ↔ Deployments/ReplicaSets**: PDBs use label selectors that typically match the same pods managed by Deployments or StatefulSets.
- Related to **Scheduler APIs** (pod placement) and **Node management** (cordoning/draining).

## Exam-Relevant Points
- Eviction is a **subresource of Pod** — the endpoint path is `.../pods/<pod-name>/eviction` (not a top-level resource).
- Both resources are in the **`policy/v1`** API group (GA since Kubernetes 1.21 / OCP 4.x).
- PodDisruptionBudgets only protect against **voluntary disruptions** (drains, evictions), NOT involuntary ones (node crashes, OOM kills).
- PDB spec uses either `minAvailable` or `maxUnavailable` (not both) to define disruption tolerance.
- `oc adm drain` honors PDBs because it uses the eviction API under the hood.
- Know that evictions are the mechanism by which `kubectl drain` / `oc adm drain` removes pods from nodes gracefully.

