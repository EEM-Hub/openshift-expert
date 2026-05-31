---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/lease-coordination-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-lease-coord.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:14



## Overview
The Lease resource (`coordination.k8s.io/v1`) is a Kubernetes Metadata API object used to implement lease-based coordination mechanisms such as leader election and node heartbeats. It is a namespaced resource that tracks which holder currently owns a lease, when it was acquired, and when it was last renewed.

## Key Concepts
- **Lease** is a core coordination primitive in Kubernetes, belonging to the `coordination.k8s.io/v1` API group
- Leases are **namespaced** resources (created within a specific namespace)
- Primary use cases: **leader election** among controller replicas and **node heartbeats** (kubelets use Leases in the `kube-node-lease` namespace)
- The `LeaseSpec` contains five key fields:
  - **`holderIdentity`** — string identifying the current lease holder
  - **`acquireTime`** — MicroTime when the lease was acquired
  - **`renewTime`** — MicroTime when the holder last renewed the lease
  - **`leaseDurationSeconds`** — how long a candidate must wait before force-acquiring an expired lease
  - **`leaseTransitions`** — count of how many times the lease has changed holders

## Commands and Syntax
API base path: `/apis/coordination.k8s.io/v1/`

| Operation | Endpoint | Method |
|-----------|----------|--------|
| List all leases (cluster-wide) | `/apis/coordination.k8s.io/v1/leases` | GET |
| List/create leases in namespace | `/apis/coordination.k8s.io/v1/namespaces/{namespace}/leases` | GET / POST |
| Delete collection in namespace | `/apis/coordination.k8s.io/v1/namespaces/{namespace}/leases` | DELETE |
| Get/update/delete specific lease | `/apis/coordination.k8s.io/v1/namespaces/{namespace}/leases/{name}` | GET / PUT / PATCH / DELETE |

Supported parameters on mutating operations: `dryRun` (set to `All` for dry-run) and `fieldValidation` (`Ignore`, `Warn`, `Strict`).

## Relationships
- **Node heartbeats**: Each node's kubelet maintains a Lease object in the `kube-node-lease` namespace to signal liveness to the control plane
- **Leader election**: Controllers and operators use Leases (replacing the older ConfigMap/Endpoints-based leader election) to coordinate which replica is active
- Related to other **Metadata APIs** in OpenShift (ConfigMap, Event, etc.)
- Part of the broader **coordination.k8s.io** API group

## Exam-Relevant Points
- Lease API group is `coordination.k8s.io/v1` — not core/v1
- Leases are **namespaced** resources
- The `leaseDurationSeconds` field determines how long before a lease can be force-acquired — this is measured against the last observed `renewTime`
- `leaseTransitions` tracks the number of holder changes (useful for monitoring leader election stability)
- The `/watch/` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `fieldValidation` defaults: `Ignore` prior to Kubernetes v1.23, `Warn` in v1.23+

