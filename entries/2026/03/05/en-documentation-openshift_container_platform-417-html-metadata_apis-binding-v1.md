---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/binding-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-binding-v1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:12



## Overview
The Binding [v1] is a Kubernetes metadata API object in OpenShift Container Platform that ties one object to another — most commonly used by the scheduler to bind a pod to a node. It has been **deprecated since Kubernetes 1.7**, with the recommended replacement being the bindings subresource of pods.

## Key Concepts
- **Binding** associates one Kubernetes object with another (e.g., pod → node assignment by the scheduler)
- **Deprecated** since Kubernetes 1.7 — use the pod bindings subresource instead
- Type is `object` with `target` as the only required field
- The `target` field is an **ObjectReference** — a generic structure that can point to any Kubernetes object by kind, name, namespace, UID, etc.
- ObjectReference fields include: `apiVersion`, `fieldPath`, `kind`, `name`, `namespace`, `resourceVersion`, `uid`
- `fieldPath` allows referencing a specific part of an object (e.g., `spec.containers{name}`)
- Supports `dryRun` and `fieldValidation` query parameters on API calls

## Commands and Syntax
**API Endpoints (POST only):**

| Endpoint | Purpose |
|----------|---------|
| `POST /api/v1/namespaces/{namespace}/bindings` | Create a Binding |
| `POST /api/v1/namespaces/{namespace}/pods/{name}/binding` | Create binding of a specific Pod (preferred) |

**fieldValidation values:**
- `Ignore` — silently drop unknown fields (default pre-v1.23)
- `Warn` — warn on unknown/duplicate fields (default v1.23+)
- `Strict` — fail on unknown/duplicate fields

**Response codes:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

## Relationships
- **Scheduler**: The primary consumer of bindings — assigns pods to nodes
- **Pods API**: The bindings subresource (`/pods/{name}/binding`) is the non-deprecated way to bind pods
- **ObjectReference**: The `target` field reuses the standard ObjectReference type found across many Kubernetes APIs
- **Metadata APIs**: Part of the core v1 metadata API group in OpenShift

## Exam-Relevant Points
- Binding is **deprecated since 1.7** — use the pods bindings subresource instead
- The only **required field** is `target`
- Binding is a **core v1 API** (not an OpenShift extension)
- The pod binding endpoint includes the pod name in the URL path: `/pods/{name}/binding`
- `fieldValidation` default changed from `Ignore` to `Warn` in Kubernetes v1.23
- Bindings are **namespace-scoped** (namespace appears in all endpoint paths)
- Only `POST` operations are available — bindings are write-once, not updatable

