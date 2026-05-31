---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/rbac_apis/rolebinding-rbac-authorization-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-rbac_apis-rolebinding-rba.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:34

## Overview
RoleBinding is a Kubernetes RBAC resource (`rbac.authorization.k8s.io/v1`) that associates a Role or ClusterRole with subjects (users, groups, or service accounts). It is namespace-scoped — a RoleBinding only grants permissions within the namespace where it exists. It references a role via `roleRef` and specifies who receives those permissions via `subjects`.

## Key Concepts
- **RoleBinding does not contain the role** — it only references it via `roleRef`
- Can reference either a **Role** (same namespace) or a **ClusterRole** (global namespace)
- **Namespace-scoped**: RoleBindings only have effect in the namespace they exist in
- `roleRef` is the only **required** field (besides standard apiVersion/kind/metadata)
- `roleRef` requires three fields: `apiGroup`, `kind`, and `name`
- Subject kinds are: **User**, **Group**, and **ServiceAccount**
- Subject `apiGroup` defaults:
  - `""` (empty) for ServiceAccount subjects
  - `"rbac.authorization.k8s.io"` for User and Group subjects
- ServiceAccount subjects require a `namespace` field; User and Group subjects must NOT have one

## Commands and Syntax
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: <name>
  namespace: <namespace>
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role          # or ClusterRole
  name: <role-name>
subjects:
- kind: User          # or Group or ServiceAccount
  name: <subject-name>
  apiGroup: rbac.authorization.k8s.io  # omit for ServiceAccount
  # namespace: <ns>   # required for ServiceAccount, omit for User/Group
```

**API Endpoints:**
| Endpoint | Methods |
|---|---|
| `/apis/rbac.authorization.k8s.io/v1/rolebindings` | GET (list all) |
| `/apis/rbac.authorization.k8s.io/v1/namespaces/{ns}/rolebindings` | GET, POST, DELETE (collection) |
| `/apis/rbac.authorization.k8s.io/v1/namespaces/{ns}/rolebindings/{name}` | GET, PUT, PATCH, DELETE |

## Relationships
- **Role / ClusterRole**: RoleBinding references these via `roleRef`; a Role is namespace-scoped while a ClusterRole is cluster-scoped
- **ClusterRoleBinding**: The cluster-scoped equivalent — grants permissions cluster-wide rather than within a single namespace
- **ServiceAccount**: A common subject type; ties RBAC permissions to pod workloads
- **Namespace**: RoleBindings are namespaced resources; they only grant access within their own namespace
- A RoleBinding referencing a **ClusterRole** still only grants permissions within the RoleBinding's namespace (this is how ClusterRoles are reused across namespaces)

## Exam-Relevant Points
- A RoleBinding can reference a **ClusterRole** — this scopes the ClusterRole's permissions down to the RoleBinding's namespace
- `roleRef` is **immutable** after creation — you must delete and recreate the RoleBinding to change the referenced role
- RoleBindings are **namespace-scoped only** — they never grant cluster-wide access
- The three valid subject kinds are **User**, **Group**, and **ServiceAccount**
- `apiGroup` and `namespace` defaults differ by subject kind — ServiceAccounts use empty apiGroup and require a namespace; Users/Groups use `rbac.authorization.k8s.io` and must not specify namespace
- The `dryRun` parameter is available on mutating operations (POST, PUT, PATCH, DELETE)
- `fieldValidation` supports three modes: **Ignore** (pre-v1.23 default), **Warn** (v1.23+ default), **Strict** (rejects unknown/duplicate fields)

