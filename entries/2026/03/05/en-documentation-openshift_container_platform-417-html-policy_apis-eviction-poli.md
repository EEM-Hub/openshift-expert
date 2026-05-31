---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/policy_apis/eviction-policy-v1
source: sources/en-documentation-openshift_container_platform-417-html-policy_apis-eviction-poli.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:24

## Overview
The Eviction resource (`policy/v1`) is a Kubernetes API object used to gracefully evict a pod from its node while respecting policies and safety constraints such as PodDisruptionBudgets. It is a subresource of Pod, meaning eviction requests are created by POSTing to the pod's `/eviction` endpoint.

## Key Concepts
- **Eviction is a subresource of Pod** — not a standalone resource; it operates on an existing pod
- **API Group/Version**: `policy/v1` (the stable version, replacing the earlier `policy/v1beta1`)
- **Type**: `object` with four properties: `apiVersion`, `kind`, `metadata`, and `deleteOptions`
- **deleteOptions**: optional `DeleteOptions` can be provided to control deletion behavior (e.g., grace period)
- **metadata**: describes the pod being evicted via standard `ObjectMeta`
- **Eviction respects safety constraints** — unlike a direct pod delete, eviction honors PodDisruptionBudgets (PDBs)

## Commands and Syntax
**API Endpoint:**
```
POST /api/v1/namespaces/{namespace}/pods/{name}/eviction
```

**Path Parameters:**
- `name` — name of the Eviction (matches the pod name)
- `namespace` — the pod's namespace

**Query Parameters:**
- `dryRun` — if set to `All`, processes all stages without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject on unknown fields)

**Response Codes:**
- `200 OK`, `201 Created`, `202 Accepted` — success (returns Eviction schema)
- `401 Unauthorized` — authentication failure

**Example (using curl):**
```bash
curl -X POST \
  https://<api-server>/api/v1/namespaces/myns/pods/mypod/eviction \
  -H "Content-Type: application/json" \
  -d '{"apiVersion":"policy/v1","kind":"Eviction","metadata":{"name":"mypod","namespace":"myns"}}'
```

## Relationships
- **PodDisruptionBudgets (PDBs)**: Eviction API checks PDBs before proceeding; if eviction would violate a PDB, the request is denied (429 Too Many Requests)
- **Pod lifecycle**: Eviction triggers graceful termination, respecting `terminationGracePeriodSeconds`
- **Node draining**: `oc adm drain` uses the Eviction API under the hood to safely remove pods from a node
- **Scheduler**: After eviction, the scheduler places the pod on another eligible node (if backed by a controller)
- **RBAC**: Requires appropriate permissions to create eviction subresources

## Exam-Relevant Points
- Eviction is a **subresource of Pod** accessed via `POST .../pods/<name>/eviction`, not a top-level resource
- The API group is `policy/v1` (stable) — know this vs the deprecated `policy/v1beta1`
- Eviction **respects PodDisruptionBudgets**; direct pod deletion does **not**
- `oc adm drain` uses the Eviction API internally
- The `dryRun` parameter allows testing eviction without actually evicting
- `fieldValidation` defaults to `Warn` in Kubernetes v1.23+ (relevant for OCP 4.x which is based on K8s 1.24+)

