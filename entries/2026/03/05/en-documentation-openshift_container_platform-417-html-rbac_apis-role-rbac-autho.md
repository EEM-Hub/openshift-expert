---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/rbac_apis/role-rbac-authorization-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-rbac_apis-role-rbac-autho.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:34



## Overview

The Role resource (`rbac.authorization.k8s.io/v1`) is a namespaced Kubernetes RBAC object that defines a logical grouping of PolicyRules. Roles grant permissions within a specific namespace and are referenced by RoleBindings to assign those permissions to users, groups, or service accounts.

## Key Concepts

- **Role is namespaced** — it only grants permissions within the namespace where it is created (unlike ClusterRole, which is cluster-scoped)
- **PolicyRule** is the building block of a Role, describing what actions are allowed on which resources
- **PolicyRule fields:**
  - `verbs` (required) — actions allowed (e.g., `get`, `list`, `create`, `update`, `delete`; `*` = all)
  - `apiGroups` — which API groups contain the target resources (`""` = core API group, `*` = all)
  - `resources` — which resources the rule applies to (`*` = all)
  - `resourceNames` — optional whitelist of specific resource names (empty = all allowed)
  - `nonResourceURLs` — partial URL paths for non-resource access; only applicable to ClusterRoles referenced from ClusterRoleBindings
- A Role contains an array of `rules`, each being a PolicyRule
- Rules **cannot** apply to both API resources and non-resource URLs simultaneously

## Commands and Syntax

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: my-namespace
  name: my-role
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  resourceNames: ["my-app"]
  verbs: ["get", "update"]
```

**Key API endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/rbac.authorization.k8s.io/v1/roles` | GET (list all) |
| `/apis/rbac.authorization.k8s.io/v1/namespaces/{namespace}/roles` | GET, POST, DELETE (collection) |
| `/apis/rbac.authorization.k8s.io/v1/namespaces/{namespace}/roles/{name}` | GET, PUT, PATCH, DELETE |

**API supports `dryRun` and `fieldValidation` parameters** on mutating operations (POST, PUT, PATCH, DELETE).

## Relationships

- **RoleBinding** references a Role to bind it to subjects (users, groups, service accounts) within the same namespace
- **ClusterRole** is the cluster-scoped equivalent; can define permissions across all namespaces and for non-resource URLs
- **ClusterRoleBinding** binds a ClusterRole cluster-wide
- Roles are part of the `rbac.authorization.k8s.io/v1` API group alongside ClusterRole, RoleBinding, and ClusterRoleBinding

## Exam-Relevant Points

- **Role is namespaced; ClusterRole is not** — this distinction is frequently tested
- `verbs` is the only **required** field in a PolicyRule
- `nonResourceURLs` only work in **ClusterRoles** referenced by **ClusterRoleBindings**, not in Roles
- `""` (empty string) represents the **core API group** (pods, services, configmaps, etc.)
- `"*"` is a wildcard for all verbs, all resources, or all API groups
- `resourceNames` provides fine-grained access to **specific named resources** within a resource type
- A Role alone does nothing — it must be paired with a **RoleBinding** to take effect
- The `fieldValidation` parameter supports three modes: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict`

