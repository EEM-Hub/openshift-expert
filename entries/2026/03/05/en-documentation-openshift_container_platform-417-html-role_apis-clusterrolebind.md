---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis/clusterrolebinding-authorization-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-role_apis-clusterrolebind.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:39

## Overview
This page documents the `ClusterRoleBinding` resource in the OpenShift-specific authorization API (`authorization.openshift.io/v1`). A ClusterRoleBinding associates users, groups, or subjects with a `ClusterRole`, granting them the permissions defined in that role at the cluster scope. This is the OpenShift-native authorization API, distinct from the Kubernetes RBAC API (`rbac.authorization.k8s.io/v1`).

## Key Concepts
- **ClusterRoleBinding** references a `ClusterRole` but does not contain it — it is a binding, not a definition of permissions.
- It can reference any `ClusterRole` in the same namespace or the global namespace.
- Adds "who" information via `Users`, `Groups`, or `Subjects`.
- **Required fields**: `subjects` and `roleRef`.
- **Compatibility level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases.
- **Legacy fields**: `userNames` and `groupNames` exist for backward compatibility with older clients/servers. Newer clients should use `subjects` only.
- The `roleRef` field is an `ObjectReference` pointing to the ClusterRole being bound.
- `subjects` is an array of `ObjectReference` objects identifying who gets the permissions.

## Commands and Syntax

**API Endpoints:**

| Method | Endpoint | Action |
|--------|----------|--------|
| `GET` | `/apis/authorization.openshift.io/v1/clusterrolebindings` | List all ClusterRoleBindings |
| `POST` | `/apis/authorization.openshift.io/v1/clusterrolebindings` | Create a ClusterRoleBinding |
| `GET` | `/apis/authorization.openshift.io/v1/clusterrolebindings/{name}` | Read a specific ClusterRoleBinding |
| `PUT` | `/apis/authorization.openshift.io/v1/clusterrolebindings/{name}` | Replace a ClusterRoleBinding |
| `PATCH` | `/apis/authorization.openshift.io/v1/clusterrolebindings/{name}` | Partially update a ClusterRoleBinding |
| `DELETE` | `/apis/authorization.openshift.io/v1/clusterrolebindings/{name}` | Delete a ClusterRoleBinding |

**Query parameters for mutating operations:**
- `dryRun=All` — process without persisting changes.
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject on unknown/duplicate).

## Relationships
- **ClusterRole**: ClusterRoleBinding references a ClusterRole via `roleRef`; useless without one.
- **authorization.openshift.io/v1 vs rbac.authorization.k8s.io/v1**: OpenShift maintains its own authorization API alongside the standard Kubernetes RBAC API. Both coexist; the OpenShift API includes legacy fields (`userNames`, `groupNames`).
- **Subjects**: Can reference Users, Groups, or ServiceAccounts.
- **Namespace scoping**: Despite the "Cluster" prefix, the doc notes that ClusterRoleBindings in a given namespace only have effect in that namespace, except the master namespace which has power in all namespaces.

## Exam-Relevant Points
- A `ClusterRoleBinding` **requires** both `subjects` and `roleRef`.
- The OpenShift authorization API group is `authorization.openshift.io/v1` — distinct from the Kubernetes `rbac.authorization.k8s.io/v1` API.
- Newer clients should use `subjects` and omit `userNames`/`groupNames` (legacy backward-compatibility fields).
- `fieldValidation=Strict` will reject requests with unknown or duplicate fields — useful for catching configuration errors.
- The `roleRef` cannot reference arbitrary roles; if it cannot be resolved, the Authorizer returns an error.
- `dryRun=All` can be used on POST, PUT, PATCH, and DELETE operations to validate without persisting.

