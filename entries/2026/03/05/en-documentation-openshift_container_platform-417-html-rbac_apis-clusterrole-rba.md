---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/rbac_apis/clusterrole-rbac-authorization-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-rbac_apis-clusterrole-rba.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:33



## Overview

ClusterRole is a cluster-scoped RBAC resource (`rbac.authorization.k8s.io/v1`) that defines a logical grouping of PolicyRules. Unlike namespace-scoped Roles, ClusterRoles apply across the entire cluster and can be referenced by both RoleBindings (to grant permissions within a namespace) and ClusterRoleBindings (to grant permissions cluster-wide).

## Key Concepts

- **ClusterRole** is a cluster-level resource — not namespaced — that groups PolicyRules into a reusable unit
- **PolicyRule** describes what actions (verbs) are allowed on which resources; it does **not** specify who or which namespace
- **AggregationRule** allows a ClusterRole to dynamically compose its rules by selecting other ClusterRoles via label selectors (`clusterRoleSelectors`). If any selector matches, that ClusterRole's permissions are merged in
- A PolicyRule's only **required field** is `verbs`
- **apiGroups**: `""` = core API group, `"*"` = all API groups
- **resources**: `"*"` = all resources; can also specify `resourceNames` as a whitelist
- **nonResourceURLs**: partial URL paths (e.g., `/api`, `/healthz`) — only applicable for ClusterRoles referenced from a **ClusterRoleBinding** (not namespaced)
- A rule applies to either API resources **or** non-resource URLs, **not both**

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/rbac.authorization.k8s.io/v1/clusterroles` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/rbac.authorization.k8s.io/v1/clusterroles/{name}` | GET (read), PUT (replace), PATCH (update), DELETE (delete) |

**Key query parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict` (reject unknown/duplicate fields)

**kubectl equivalents:**
```bash
oc get clusterroles
oc describe clusterrole <name>
oc create clusterrole <name> --verb=get,list --resource=pods
oc delete clusterrole <name>
```

## Relationships

- **ClusterRoleBinding** binds a ClusterRole to users/groups/service accounts cluster-wide
- **RoleBinding** can reference a ClusterRole to grant its permissions within a specific namespace
- **Role** is the namespace-scoped equivalent of ClusterRole
- **AggregationRule** creates parent-child relationships between ClusterRoles (e.g., the built-in `admin`, `edit`, `view` roles aggregate from smaller ClusterRoles)
- **ServiceAccounts**, **Users**, and **Groups** are the subjects that get bound to ClusterRoles

## Exam-Relevant Points

- ClusterRoles are **cluster-scoped** — they are not created within a namespace
- A **RoleBinding** can reference a ClusterRole (granting its permissions only within the RoleBinding's namespace)
- A **ClusterRoleBinding** grants permissions cluster-wide
- `nonResourceURLs` only work when the ClusterRole is referenced from a **ClusterRoleBinding**, not a RoleBinding
- `verbs` is the only **required** field in a PolicyRule
- Aggregation rules let you compose ClusterRoles dynamically using label selectors — this is how default roles like `admin` automatically include permissions from addon ClusterRoles
- The `"*"` wildcard can be used for apiGroups, resources, and verbs to mean "all"
- `fieldValidation=Strict` rejects unknown or duplicate fields in the request body (useful for catching YAML errors)

