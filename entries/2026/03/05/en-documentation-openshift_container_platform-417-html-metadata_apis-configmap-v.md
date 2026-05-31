---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/configmap-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-configmap-v.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:13

## Overview
ConfigMap is a core Kubernetes v1 API resource used in OpenShift Container Platform to hold configuration data that pods consume. It is a namespaced resource supporting both UTF-8 text data and binary data, with an optional immutability feature. The API provides standard CRUD endpoints plus watch capabilities.

## Key Concepts
- **ConfigMap** stores configuration data as key-value pairs for pod consumption
- Two data fields: `data` (UTF-8 strings) and `binaryData` (arbitrary byte sequences)
- Keys in `data` and `binaryData` must not overlap (enforced at validation)
- Key naming rules: alphanumeric characters, `-`, `_`, or `.` only
- **Immutable ConfigMaps**: setting `immutable: true` prevents data updates; only metadata can still be modified. Defaults to nil (mutable)
- `binaryData` requires apiserver and kubelet v1.10+
- ConfigMap is a **namespaced** resource (operations scoped to `/api/v1/namespaces/{namespace}/configmaps`)
- API group: core (`v1`) — no group prefix needed

## Commands and Syntax
```bash
# List all ConfigMaps across namespaces
GET /api/v1/configmaps

# List ConfigMaps in a namespace
GET /api/v1/namespaces/{namespace}/configmaps

# Create a ConfigMap
POST /api/v1/namespaces/{namespace}/configmaps

# Read a specific ConfigMap
GET /api/v1/namespaces/{namespace}/configmaps/{name}

# Update (replace) a ConfigMap
PUT /api/v1/namespaces/{namespace}/configmaps/{name}

# Partially update a ConfigMap
PATCH /api/v1/namespaces/{namespace}/configmaps/{name}

# Delete a ConfigMap
DELETE /api/v1/namespaces/{namespace}/configmaps/{name}

# Delete all ConfigMaps in a namespace
DELETE /api/v1/namespaces/{namespace}/configmaps
```

**Query parameters of note:**
- `dryRun=All` — validates without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject on unknowns/duplicates)

## Relationships
- **Pods** consume ConfigMaps via environment variables or volume mounts
- Part of the **Metadata APIs** category in OpenShift documentation
- Related to **Secrets** (similar structure but for sensitive data)
- Works alongside **Deployments/DeploymentConfigs** — ConfigMap changes can trigger rollouts
- The `immutable` field relates to cluster performance optimization (reduces watch load on API server)

## Exam-Relevant Points
- ConfigMap is a **core v1 API** resource — `apiVersion: v1`, `kind: ConfigMap`
- Keys in `data` and `binaryData` **must not overlap**
- **Immutable ConfigMaps** cannot have their `data` or `binaryData` updated once `immutable: true` is set; you must delete and recreate
- ConfigMaps are **namespaced** — they exist within a specific namespace
- The `/watch/` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `fieldValidation: Strict` rejects requests with unknown or duplicate fields (returns BadRequest)
- ConfigMaps do **not** provide encryption — use Secrets for sensitive data

