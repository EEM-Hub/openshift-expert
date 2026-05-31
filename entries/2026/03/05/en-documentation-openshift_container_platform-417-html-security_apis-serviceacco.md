---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/serviceaccount-v1
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-serviceacco.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:51



## Overview

The ServiceAccount API resource (v1) in OpenShift Container Platform binds together a human-readable name, an authenticatable/authorizable principal, and a set of secrets. It is a core Kubernetes resource used to provide identity for pods and processes running within a cluster, controlling what API operations they can perform and what image registries they can access.

## Key Concepts

- **ServiceAccount** is a `v1` core API object (not OpenShift-specific) — it exists in every namespace
- Binds three things: a **name**, a **principal** (for authn/authz), and a **set of secrets**
- **`automountServiceAccountToken`** — boolean that controls whether pods running as this SA automatically get an API token mounted; can be overridden at the pod level
- **`imagePullSecrets`** — references to secrets used by the **kubelet** (not the pod) for pulling container images; distinct from regular secrets because they are not mountable into pods
- **`secrets`** — list of secrets pods using this SA are allowed to use; pods are **only restricted** to this list if the annotation `kubernetes.io/enforce-mountable-secrets` is set to `"true"`
- For obtaining tokens outside of pods, use the **TokenRequest API** or manually create token secrets — do not rely on auto-generated SA token secrets in the `secrets` field

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/api/v1/serviceaccounts` | `GET` (list/watch all) |
| `/api/v1/namespaces/{namespace}/serviceaccounts` | `GET` (list), `POST` (create), `DELETE` (delete collection) |
| `/api/v1/namespaces/{namespace}/serviceaccounts/{name}` | `GET`, `PUT` (replace), `PATCH`, `DELETE` |

**Key parameters for write operations:**
- `dryRun=All` — validates without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fails on unknown/duplicate fields)

## Relationships

- **Secrets** — ServiceAccounts reference secrets for both API tokens and image pull credentials
- **Pods** — every pod runs under a ServiceAccount; the SA determines token mounting and accessible secrets
- **RBAC** — ServiceAccounts are principals that can be bound to Roles/ClusterRoles via RoleBindings
- **TokenRequest API** — the modern mechanism for obtaining short-lived tokens for a ServiceAccount
- **Security Context Constraints (SCCs)** — in OpenShift, SCCs can be granted to ServiceAccounts to control pod security privileges

## Exam-Relevant Points

- `automountServiceAccountToken: false` on the SA disables automatic token mounting for all pods using that SA, but **pod-level settings override** SA-level settings
- `imagePullSecrets` are accessed by the **kubelet**, not by the pod itself — this is a key distinction from regular secrets
- The `kubernetes.io/enforce-mountable-secrets` annotation must be set to `"true"` to actually restrict which secrets a pod can mount via the SA's `secrets` list
- The recommended way to get tokens for use outside pods is the **TokenRequest API**, not the auto-generated secrets
- ServiceAccounts are **namespace-scoped** resources accessed via `/api/v1/namespaces/{namespace}/serviceaccounts`
- The `/api/v1/watch/` endpoints are **deprecated** — use the `watch` query parameter on list operations instead

