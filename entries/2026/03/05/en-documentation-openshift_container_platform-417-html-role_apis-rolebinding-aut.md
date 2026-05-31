---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis/rolebinding-authorization-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-role_apis-rolebinding-aut.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:40



## Overview

This page documents the OpenShift-specific `RoleBinding` resource under the `authorization.openshift.io/v1` API group. A RoleBinding associates users, groups, or subjects with a Role (without embedding it), granting permissions within a namespace or referencing the global namespace. This is the OpenShift-native authorization API, distinct from the standard Kubernetes `rbac.authorization.k8s.io/v1` RoleBinding.

## Key Concepts

- **RoleBinding** references a Role but does not contain it; it can reference any Role in the same namespace or the global namespace.
- Required fields: `subjects` and `roleRef`.
- **roleRef** can only reference the current namespace or the global namespace. If unresolvable, the Authorizer must return an error.
- **subjects** holds object references for authorization. When `userNames` or `groupNames` are specified, `subjects` is ignored (legacy compatibility).
- **userNames** and **groupNames** are legacy fields for backward compatibility — newer clients should use `subjects` only.
- RoleBindings are namespace-scoped: they only have effect in the namespace where they exist, **except** in the master namespace which has power across all namespaces.
- Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases.

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods | Purpose |
|----------|---------|---------|
| `/apis/authorization.openshift.io/v1/rolebindings` | GET | List all RoleBindings across namespaces |
| `/apis/authorization.openshift.io/v1/namespaces/{namespace}/rolebindings` | GET, POST | List or create RoleBindings in a namespace |
| `/apis/authorization.openshift.io/v1/namespaces/{namespace}/rolebindings/{name}` | GET, PUT, PATCH, DELETE | CRUD on a specific RoleBinding |

**Query parameters for write operations:**
- `dryRun=All` — process without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject unknown/duplicate fields)

## Relationships

- **Role** — the RoleBinding references a Role via `roleRef`; the Role defines the actual permissions.
- **ClusterRoleBinding** — the cluster-scoped equivalent for granting permissions across all namespaces.
- **`rbac.authorization.k8s.io/v1`** — the standard Kubernetes RBAC API; OpenShift supports both but `authorization.openshift.io/v1` is OpenShift-specific.
- **Subjects / Users / Groups** — the identities that are bound to a role through the RoleBinding.
- **Namespaces** — RoleBindings are namespace-scoped and only grant permissions within their namespace (master namespace is the exception).

## Exam-Relevant Points

- The `authorization.openshift.io/v1` API group is OpenShift-specific, separate from Kubernetes RBAC (`rbac.authorization.k8s.io/v1`).
- RoleBindings in a given namespace only have effect in that namespace, **except the master namespace** which has power in all namespaces.
- A RoleBinding **references** a Role — it does not contain/embed it.
- Both `subjects` and `roleRef` are required fields.
- `userNames` and `groupNames` are legacy fields; modern clients should use `subjects` exclusively.
- `fieldValidation=Strict` will reject requests with unknown or duplicate fields (useful for catching configuration errors).
- `dryRun=All` allows testing changes without persisting them.

