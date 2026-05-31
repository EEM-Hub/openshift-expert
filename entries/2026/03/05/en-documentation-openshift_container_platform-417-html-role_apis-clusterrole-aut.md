---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis/clusterrole-authorization-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-role_apis-clusterrole-aut.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:39



## Overview

This page documents the `ClusterRole` resource in the `authorization.openshift.io/v1` API group for OpenShift Container Platform 4.17. A ClusterRole is a cluster-scoped logical grouping of PolicyRules that can be referenced by ClusterRoleBindings to grant permissions across the entire cluster. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **ClusterRole** is a cluster-wide (non-namespaced) collection of PolicyRules — it defines *what* actions are allowed but not *who* they apply to
- **PolicyRule** describes a single permission: which verbs can be performed on which resources; required fields are `verbs` and `resources`
- **AggregationRule** allows a ClusterRole's rules to be automatically built by aggregating other ClusterRoles; when set, direct edits to `rules` are overwritten by the controller
- **apiGroups**: if left empty in a PolicyRule, both Kubernetes and OpenShift API groups are assumed (permits actions in either)
- **nonResourceURLs**: supports partial URL paths with wildcard (`*`) allowed only as the final path segment
- **resourceNames**: optional whitelist; empty means all resource instances are allowed
- The only required top-level field is `rules`
- This is the **OpenShift-specific** ClusterRole API (`authorization.openshift.io/v1`), distinct from the upstream Kubernetes `rbac.authorization.k8s.io/v1` ClusterRole

## Commands and Syntax

**API Endpoints:**

| Method | Endpoint | Action |
|--------|----------|--------|
| `GET` | `/apis/authorization.openshift.io/v1/clusterroles` | List all ClusterRoles |
| `POST` | `/apis/authorization.openshift.io/v1/clusterroles` | Create a ClusterRole |
| `GET` | `/apis/authorization.openshift.io/v1/clusterroles/{name}` | Read a specific ClusterRole |
| `PUT` | `/apis/authorization.openshift.io/v1/clusterroles/{name}` | Replace a ClusterRole |
| `PATCH` | `/apis/authorization.openshift.io/v1/clusterroles/{name}` | Partially update a ClusterRole |
| `DELETE` | `/apis/authorization.openshift.io/v1/clusterroles/{name}` | Delete a ClusterRole |

**Common query parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject on unknown/duplicate)

## Relationships

- **ClusterRoleBinding**: references a ClusterRole to bind its permissions to users/groups/service accounts cluster-wide
- **RoleBinding**: can also reference a ClusterRole but scopes the permissions to a specific namespace
- **Role** (namespaced): the namespace-scoped counterpart; defines permissions within a single namespace
- **PolicyRule**: the building block shared by both Role and ClusterRole
- **AggregationRule**: connects multiple ClusterRoles by label selector, allowing composite roles
- The OpenShift `authorization.openshift.io/v1` API coexists with the Kubernetes `rbac.authorization.k8s.io/v1` RBAC API

## Exam-Relevant Points

- ClusterRoles are **cluster-scoped** — they are not confined to a namespace
- The `rules` field is **required** on a ClusterRole; each PolicyRule requires `verbs` and `resources`
- An empty `apiGroups` in a PolicyRule means **both Kubernetes and OpenShift API groups** are included
- **AggregationRule** makes rules controller-managed — manual edits to `rules` will be overwritten
- `fieldValidation=Strict` rejects requests containing unknown or duplicate fields (important for API hygiene)
- `dryRun=All` can be used on create, update, patch, and delete operations to test without side effects
- ClusterRoles define permissions but do **not** specify subjects — that is the job of ClusterRoleBindings/RoleBindings
- Compatibility Level 1 means this API is stable for at least 12 months or 3 minor releases

