---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/clusteroperator-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-clusteroperat.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:47



## Overview

The `ClusterOperator` custom resource (`config.openshift.io/v1`) is the standard mechanism by which OpenShift operators report their current state to the cluster. Each operator creates and maintains a ClusterOperator object that conveys version information, status conditions, and references to related objects. It is a cluster-scoped, stable (Compatibility Level 1) API resource.

## Key Concepts

- **ClusterOperator** is a Custom Resource that holds the current state of an operator; operators use it to convey their status to the rest of the cluster.
- **Compatibility Level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).
- The `spec` field is intentionally minimal — it holds configuration that could apply to any operator.
- The `status` field is where all meaningful state lives, containing:
  - **conditions[]** — describes the state of the operator's managed/monitored components (required fields: `type`, `status`, `lastTransitionTime`).
  - **relatedObjects[]** — references to objects that are "interesting" or related (e.g., operator namespaces, operand namespaces, driving resources). Required fields: `group`, `name`, `resource`.
  - **versions[]** — operator and operand version tuples. Required fields: `name`, `version`.
- Condition `status` values: `True`, `False`, `Unknown`.
- **Version reporting rule**: An operator reports a new "operator" version only when it has rolled out the new version to all of its operands. The `version` field must always match the Available operand version (not the target version during a rollout).
- Available operators **must** report their own version with the name `"operator"`.

## Commands and Syntax

```bash
# List all cluster operators
oc get clusteroperators

# Get a specific cluster operator
oc get clusteroperator <name> -o yaml

# API endpoint to list all
GET /apis/config.openshift.io/v1/clusteroperators

# API endpoint for a specific operator
GET /apis/config.openshift.io/v1/clusteroperators/{name}

# Read status subresource
GET /apis/config.openshift.io/v1/clusteroperators/{name}/status

# Update status subresource
PUT /apis/config.openshift.io/v1/clusteroperators/{name}/status
```

**API Endpoints Summary:**
| Endpoint | Methods |
|----------|---------|
| `/apis/config.openshift.io/v1/clusteroperators` | DELETE (collection), GET (list), POST (create) |
| `/apis/config.openshift.io/v1/clusteroperators/{name}` | DELETE, GET, PATCH, PUT |
| `/apis/config.openshift.io/v1/clusteroperators/{name}/status` | GET, PATCH, PUT |

## Relationships

- **ClusterVersion** — the Cluster Version Operator (CVO) watches ClusterOperator objects to determine overall cluster upgrade status and health.
- **Operators** — each core OpenShift operator (e.g., `openshift-apiserver`, `kube-apiserver`, `ingress`, `dns`, `authentication`, `monitoring`) creates its own ClusterOperator CR.
- **`oc adm upgrade`** — upgrade status depends on ClusterOperator conditions (Available, Progressing, Degraded).
- **relatedObjects** connects ClusterOperators to their managed namespaces, deployments, and config resources.

## Exam-Relevant Points

- `oc get clusteroperators` (or `oc get co`) is the primary command to check the health of all cluster operators.
- The three standard condition types to know: **Available**, **Progressing**, **Degraded**.
- An operator reports a new version only **after** it has finished rolling out to all operands — not when the rollout starts.
- ClusterOperator is **cluster-scoped** (not namespaced) and belongs to the `config.openshift.io/v1` API group.
- The `relatedObjects` field helps identify which namespaces and resources an operator manages — useful for troubleshooting.
- `spec` is required but intentionally empty/minimal; all operator state is in `status`.

