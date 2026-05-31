---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis/resourcequota-v1
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis-r.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:43



## Overview

The ResourceQuota API (v1) defines aggregate resource consumption limits enforced per namespace in OpenShift Container Platform. It is a core Kubernetes object used to constrain the total amount of resources (CPU, memory, object counts, etc.) that can be consumed within a single namespace, preventing any one team or project from monopolizing cluster resources.

## Key Concepts

- **ResourceQuota is namespace-scoped** — it enforces aggregate limits within a single namespace, not cluster-wide
- **spec.hard** — defines the desired hard limits for each named resource (e.g., `cpu`, `memory`, `pods`, `services`)
- **status.hard** — the currently enforced hard limits
- **status.used** — the current observed total usage of resources in the namespace
- **Scopes** — quotas can be filtered to apply only to certain objects using scopes:
  - `BestEffort` — pods with best-effort QoS
  - `NotBestEffort` — pods without best-effort QoS
  - `Terminating` — pods where `spec.activeDeadlineSeconds >= 0`
  - `NotTerminating` — pods where `spec.activeDeadlineSeconds` is nil
  - `PriorityClass` — pods that reference a priority class
  - `CrossNamespacePodAffinity` — pods with cross-namespace pod (anti)affinity
- **scopeSelector** — uses `matchExpressions` with operators (`In`, `NotIn`, `Exists`, `DoesNotExist`) to combine scope filters with AND logic
- Resource quantities use the Kubernetes `Quantity` type

## Commands and Syntax

**API Endpoints:**
- `GET /api/v1/resourcequotas` — list all ResourceQuotas cluster-wide
- `GET /api/v1/namespaces/{namespace}/resourcequotas` — list quotas in a namespace
- `POST /api/v1/namespaces/{namespace}/resourcequotas` — create a quota
- `GET /api/v1/namespaces/{namespace}/resourcequotas/{name}` — read a specific quota
- `PUT /api/v1/namespaces/{namespace}/resourcequotas/{name}` — replace a quota
- `PATCH /api/v1/namespaces/{namespace}/resourcequotas/{name}` — partially update a quota
- `DELETE /api/v1/namespaces/{namespace}/resourcequotas/{name}` — delete a quota
- `GET /api/v1/namespaces/{namespace}/resourcequotas/{name}/status` — read quota status
- `PUT|PATCH /api/v1/namespaces/{namespace}/resourcequotas/{name}/status` — update quota status

**Common parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`)

## Relationships

- **LimitRange** — works alongside ResourceQuota; LimitRange sets per-pod/container defaults and limits, while ResourceQuota sets aggregate namespace limits
- **Namespaces/Projects** — ResourceQuota is meaningless without namespaces; it's the primary mechanism for multi-tenant resource governance
- **QoS classes** — scopes like `BestEffort` and `NotBestEffort` tie directly to Kubernetes Quality of Service classifications
- **PriorityClass** — the `PriorityClass` scope allows quotas to be applied per priority level
- **ClusterResourceQuota** (OpenShift-specific) — extends quota concepts across multiple namespaces using label selectors

## Exam-Relevant Points

- ResourceQuota enforces limits **per namespace**, not per pod or per cluster
- The `status.used` field shows **current consumption** against the quota
- Scope selectors use **AND logic** — all conditions must match
- The `scopeSelector.matchExpressions` operators are `In`, `NotIn`, `Exists`, `DoesNotExist`
- `Terminating` scope matches pods with `activeDeadlineSeconds >= 0`; `NotTerminating` matches when it's nil
- The `/status` subresource is separate from the main resource endpoint
- Watch endpoints are **deprecated** in favor of using the `watch` parameter on list operations
- `fieldValidation=Strict` rejects requests with unknown or duplicate fields (default is `Warn` in v1.23+)

