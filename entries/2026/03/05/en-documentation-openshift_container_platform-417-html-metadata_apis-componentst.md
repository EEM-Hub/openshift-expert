---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/componentstatus-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-componentst.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:12

## Overview
ComponentStatus is a core Kubernetes v1 API resource that holds cluster validation information about control plane components. It is **deprecated since Kubernetes v1.19+** and remains available in OpenShift 4.17 only for backward compatibility.

## Key Concepts
- **ComponentStatus** (and **ComponentStatusList**) report the health/validation state of cluster components (e.g., etcd, scheduler, controller-manager).
- The resource is **deprecated** — it should not be relied upon for new tooling or automation.
- Each ComponentStatus contains a list of **conditions**, each with a required `type` and `status` field.
- The only valid condition type is `"Healthy"`, with status values of `"True"`, `"False"`, or `"Unknown"`.
- Conditions may optionally include `error` (error code) and `message` (human-readable detail).
- This is a **read-only** API — there are only `GET` endpoints (no create, update, or delete).

## Commands and Syntax
```bash
# List all component statuses
oc get componentstatuses
# or via API
GET /api/v1/componentstatuses

# Get a specific component's status
GET /api/v1/componentstatuses/{name}
```

**Condition object structure:**
```yaml
conditions:
  - type: "Healthy"
    status: "True"    # "True", "False", or "Unknown"
    message: "ok"
    error: ""
```

## Relationships
- Part of the **Metadata APIs** group in OpenShift documentation.
- Uses standard Kubernetes `ObjectMeta` for metadata.
- Related to cluster health monitoring — functionally superseded by more modern health-checking mechanisms (e.g., node conditions, operator status, `oc adm top`, cluster operators).
- Deprecated alongside broader Kubernetes API lifecycle changes starting in v1.19.

## Exam-Relevant Points
- **ComponentStatus is deprecated since v1.19** — know this for questions about API deprecations.
- It is a **read-only, cluster-scoped** resource (no namespace, no write operations).
- The only valid condition `type` is `"Healthy"`.
- Valid `status` values: `"True"`, `"False"`, `"Unknown"`.
- Both `type` and `status` are **required** fields on condition objects.
- Modern OpenShift clusters should use `oc get clusteroperators` or similar mechanisms instead of relying on ComponentStatus.

