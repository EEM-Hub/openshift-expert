---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/replicaset-apps-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-replicaset.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:32



## Overview
The ReplicaSet resource (`apps/v1`) ensures that a specified number of pod replicas are running at any given time. This page documents the ReplicaSet API specification, status fields, and REST API endpoints available in OpenShift Container Platform 4.17.

## Key Concepts
- **ReplicaSet** ensures a desired number of identical pod replicas are running; it is a `apps/v1` resource of type `object`
- **`.spec.selector`** is the only required spec field — a LabelSelector that must match the pod template's labels to identify which pods the ReplicaSet manages
- **`.spec.replicas`** defaults to 1; distinguishes between explicit zero and unspecified
- **`.spec.minReadySeconds`** defines how long a new pod must be ready (without crashes) before it counts as available; defaults to 0
- **`.spec.template`** is the PodTemplateSpec used to create new pods when the replica count is not met
- If ReplicaSet metadata labels are empty, they default to match the managed pod labels
- **Status fields** track: `replicas` (observed), `readyReplicas`, `availableReplicas`, `fullyLabeledReplicas`, `observedGeneration`, and `conditions`
- **ReplicaSetCondition** requires `type` and `status` (True/False/Unknown) and optionally includes `reason`, `message`, and `lastTransitionTime`

## Commands and Syntax
ReplicaSets are typically managed indirectly via Deployments, but direct API access is available:

| Operation | Endpoint | Method |
|-----------|----------|--------|
| List all (cluster-wide) | `/apis/apps/v1/replicasets` | GET |
| List in namespace | `/apis/apps/v1/namespaces/{namespace}/replicasets` | GET |
| Create | `/apis/apps/v1/namespaces/{namespace}/replicasets` | POST |
| Read | `/apis/apps/v1/namespaces/{namespace}/replicasets/{name}` | GET |
| Update (full) | `/apis/apps/v1/namespaces/{namespace}/replicasets/{name}` | PUT |
| Patch | `/apis/apps/v1/namespaces/{namespace}/replicasets/{name}` | PATCH |
| Delete | `/apis/apps/v1/namespaces/{namespace}/replicasets/{name}` | DELETE |
| Delete collection | `/apis/apps/v1/namespaces/{namespace}/replicasets` | DELETE |
| Read status | `/apis/apps/v1/namespaces/{namespace}/replicasets/{name}/status` | GET |
| Update status | `/apis/apps/v1/namespaces/{namespace}/replicasets/{name}/status` | PUT/PATCH |

- **`dryRun`** parameter: set to `All` to validate without persisting changes
- **`fieldValidation`** parameter: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (reject unknown/duplicate fields)
- Watch endpoints exist but are deprecated in favor of using the `watch` query parameter on list operations

## Relationships
- **Deployment → ReplicaSet → Pod**: Deployments create and manage ReplicaSets; ReplicaSets create and manage Pods. Users should almost always use Deployments rather than ReplicaSets directly.
- **LabelSelector**: The `selector` field ties the ReplicaSet to its pods via label matching — identical mechanism used by Services and other controllers.
- **PodTemplateSpec**: Shared with Deployments, DaemonSets, Jobs, and other workload controllers.
- **ReplicationController**: The older predecessor to ReplicaSet; ReplicaSet adds set-based label selectors.

## Exam-Relevant Points
- ReplicaSets belong to the `apps/v1` API group — not `v1` or `extensions`
- The **selector is required** in the spec; replicas and template are optional (replicas defaults to 1)
- The selector **must match** the pod template's labels — a mismatch will be rejected
- `minReadySeconds` controls when a pod is counted as **available** (not just ready)
- The distinction between `readyReplicas` and `availableReplicas`: available means ready for at least `minReadySeconds`
- In practice, you should manage ReplicaSets through **Deployments**, not directly
- The `/status` subresource can be read and updated independently from the main resource
- Watch endpoints are **deprecated** — use `?watch=true` parameter on list endpoints instead

