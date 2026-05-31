---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/rbac_apis/clusterrolebinding-rbac-authorization-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-rbac_apis-clusterrolebind.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:33



## Overview

ClusterRoleBinding is a Kubernetes RBAC API resource (`rbac.authorization.k8s.io/v1`) that binds a ClusterRole to one or more subjects (users, groups, or service accounts) at the cluster scope. Unlike namespaced RoleBindings, ClusterRoleBindings grant permissions cluster-wide. The resource references a ClusterRole but does not contain it.

## Key Concepts

- **ClusterRoleBinding** is of type `object` with one required field: `roleRef`
- **roleRef** (required fields: `apiGroup`, `kind`, `name`) — points to the ClusterRole being granted; immutable after creation
- **subjects** — an array of references to Users, Groups, or ServiceAccounts that receive the role's permissions
- Subject `kind` values: `"User"`, `"Group"`, `"ServiceAccount"`
- Subject `apiGroup` defaults: `""` for ServiceAccount, `"rbac.authorization.k8s.io"` for User and Group
- Subject `namespace` is only relevant for ServiceAccounts; setting it on User/Group should produce an error
- ClusterRoleBindings operate in the **global namespace** — they are not scoped to a single namespace

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/rbac.authorization.k8s.io/v1/clusterrolebindings` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/rbac.authorization.k8s.io/v1/clusterrolebindings/{name}` | GET, PUT (replace), PATCH, DELETE |

**Example manifest structure:**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: <binding-name>
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: <cluster-role-name>
subjects:
- kind: User | Group | ServiceAccount
  name: <subject-name>
  apiGroup: rbac.authorization.k8s.io  # omit for ServiceAccount
  namespace: <ns>                       # only for ServiceAccount
```

**Query parameters:** `dryRun` (All) and `fieldValidation` (Ignore/Warn/Strict) are supported on mutating operations.

## Relationships

- **ClusterRole** — the role being referenced; defines the actual permissions (verbs on resources)
- **RoleBinding** — the namespaced counterpart; grants permissions within a single namespace
- **ServiceAccount** — a common subject type; requires `namespace` to be set in the subject
- **RBAC authorization** — ClusterRoleBindings are one of the core mechanisms the API server uses to authorize requests

## Exam-Relevant Points

- `roleRef` is **required** and **immutable** — to change the referenced role, you must delete and recreate the binding
- ClusterRoleBinding grants permissions **cluster-wide**, not per-namespace
- Subject kind `ServiceAccount` uses apiGroup `""` (core API group), while `User` and `Group` use `rbac.authorization.k8s.io`
- Setting `namespace` on a User or Group subject is an error
- The `fieldValidation` parameter defaults to `Warn` in Kubernetes v1.23+ (Strict fails on unknown/duplicate fields)
- Watch endpoints are **deprecated** in favor of using the `watch` query parameter on list operations

