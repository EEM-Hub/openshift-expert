---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/namespace-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-namespace-v.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:15

## Overview
The Namespace resource (API version `v1`) is a core Kubernetes object in OpenShift that provides a scope for names, enabling logical isolation of resources within a cluster. This page documents the Namespace object specification, status fields, and all REST API endpoints for managing namespaces in OpenShift Container Platform 4.17.

## Key Concepts
- **Namespace** provides a scope for Names; use of multiple namespaces is optional
- Namespace is a `v1` core API resource (not under any API group — it's at `/api/v1/`)
- **Spec** contains only `finalizers` — an opaque list of values that must be empty before the namespace can be permanently deleted from storage
- **Status** tracks:
  - `phase`: either `Active` (available for use) or `Terminating` (undergoing graceful termination)
  - `conditions[]`: each condition requires `type` and `status` (True/False/Unknown), plus optional `lastTransitionTime`, `message`, `reason`
- **Finalizers** are the mechanism that prevents premature deletion — a namespace stuck in `Terminating` typically has uncleared finalizers
- `fieldValidation` parameter supports three modes: `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict` (fails on unknown/duplicate fields)

## Commands and Syntax

### API Endpoints
| Endpoint | Methods | Purpose |
|----------|---------|---------|
| `/api/v1/namespaces` | GET, POST | List/watch or create namespaces |
| `/api/v1/namespaces/{name}` | GET, PUT, PATCH, DELETE | CRUD on a specific namespace |
| `/api/v1/namespaces/{name}/status` | GET, PUT, PATCH | Read/update namespace status |
| `/api/v1/namespaces/{name}/finalize` | PUT | Replace finalizers (used to unstick terminating namespaces) |
| `/api/v1/watch/namespaces` | GET | Watch namespace list (deprecated) |
| `/api/v1/watch/namespaces/{name}` | GET | Watch single namespace (deprecated) |

### Common CLI equivalents
```bash
oc get namespaces
oc create namespace <name>
oc delete namespace <name>
oc get namespace <name> -o yaml
```

### Unsticking a terminating namespace (via finalize endpoint)
```bash
# Remove finalizers to allow deletion of a stuck namespace
oc get namespace <name> -o json | jq '.spec.finalizers = []' | \
  oc replace --raw "/api/v1/namespaces/<name>/finalize" -f -
```

## Relationships
- **Projects**: In OpenShift, Projects wrap Namespaces with additional annotations and RBAC; every Project creates a corresponding Namespace
- **RBAC**: RoleBindings and Roles are namespace-scoped
- **Resource Quotas and LimitRanges**: Applied per-namespace to control resource consumption
- **Network Policies**: Scoped to namespaces for pod-to-pod traffic control
- **All namespace-scoped resources** (Pods, Services, Deployments, ConfigMaps, Secrets, etc.) exist within a Namespace

## Exam-Relevant Points
- Namespaces have exactly two phases: **Active** and **Terminating**
- The `/finalize` subresource endpoint is how you resolve a namespace stuck in `Terminating` state — by clearing its finalizers
- Namespace is a **core v1 API** resource (not apps/v1, not an OpenShift extension)
- The `watch` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `dryRun=All` parameter allows testing mutations without persisting changes
- `fieldValidation` default changed at Kubernetes v1.23: from `Ignore` to `Warn`
- Deleting a namespace returns `200 OK` or `202 Accepted` (accepted means deletion is in progress, not yet complete)
- NamespaceCondition requires both `type` and `status` fields

