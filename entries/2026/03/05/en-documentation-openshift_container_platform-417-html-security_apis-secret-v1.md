---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/secret-v1
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-secret-v1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:50

## Overview
The Secret API (v1) in OpenShift Container Platform defines how secret data is stored and managed within Kubernetes. Secrets hold sensitive data (passwords, tokens, keys) as base64-encoded values, with a maximum total size constraint (MaxSecretSize). The API provides full CRUD operations on secrets, which are namespace-scoped resources.

## Key Concepts
- **Secret** is a core v1 API object — not OpenShift-specific, it's a standard Kubernetes resource
- Secret data values are **base64-encoded** (RFC 4648 Section 4), not encrypted at rest by default
- Total bytes of all values in `data` must be less than **MaxSecretSize** (1 MB)
- **`data`** field: base64-encoded key-value pairs; keys must be alphanumeric, `-`, `_`, or `.`
- **`stringData`** field: write-only convenience field for non-binary data in plain string form; merged into `data` on write, never returned on read
- **`immutable`** field: when set to `true`, prevents data updates (only metadata can change); defaults to nil (mutable)
- **`type`** field: facilitates programmatic handling (e.g., `Opaque`, `kubernetes.io/tls`, `kubernetes.io/dockerconfigjson`)
- Secrets are **namespace-scoped** resources

## Commands and Syntax
**API Endpoints:**
| Endpoint | Methods | Purpose |
|----------|---------|---------|
| `/api/v1/secrets` | GET | List/watch secrets across all namespaces |
| `/api/v1/namespaces/{namespace}/secrets` | GET, POST, DELETE | List, create, or delete collection in a namespace |
| `/api/v1/namespaces/{namespace}/secrets/{name}` | GET, PUT, PATCH, DELETE | CRUD on a specific secret |

**Query Parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject bad requests)

**Response Codes:**
- `200 OK`, `201 Created`, `202 Accepted` for successful operations
- `401 Unauthorized` for auth failures

**Watch endpoints** (`/api/v1/watch/...`) are **deprecated** — use the `watch` parameter on list operations instead.

## Relationships
- **Security APIs** — Secrets are part of the OpenShift Security APIs group
- **Pods/Deployments** — Secrets are consumed by pods as environment variables or mounted volumes
- **ServiceAccounts** — automatically associated with secrets for image pull and API access
- **ConfigMaps** — similar structure but for non-sensitive configuration data
- **RBAC** — access to secrets is controlled via Roles/ClusterRoles
- **SealedSecrets / External Secrets** — third-party solutions for encrypting secrets at rest in Git

## Exam-Relevant Points
- Secret data is **base64-encoded, not encrypted** — this is a common exam distinction
- `stringData` is **write-only** — it never appears in API responses; merged into `data` on creation
- Keys in secret data are restricted to **alphanumeric characters, `-`, `_`, `.`**
- Setting `immutable: true` prevents data modification (only metadata can change)
- Secrets are **namespace-scoped** — accessed via `/api/v1/namespaces/{namespace}/secrets`
- The `type` field determines secret behavior (e.g., `kubernetes.io/tls` requires `tls.crt` and `tls.key` keys)
- Watch endpoints are deprecated in favor of list operations with the `watch` parameter
- `fieldValidation: Strict` rejects requests with unknown or duplicate fields (important for v1.23+)

