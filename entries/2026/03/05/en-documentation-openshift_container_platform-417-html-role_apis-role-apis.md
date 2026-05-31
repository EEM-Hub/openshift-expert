---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis/role-apis
source: sources/en-documentation-openshift_container_platform-417-html-role_apis-role-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:40

## Overview
This page documents the Role APIs in OpenShift Container Platform 4.17 under the `authorization.openshift.io/v1` API group. It covers five core RBAC (Role-Based Access Control) API objects: ClusterRoleBinding, ClusterRole, RoleBindingRestriction, RoleBinding, and Role. These are OpenShift-native authorization objects (distinct from the Kubernetes `rbac.authorization.k8s.io/v1` equivalents).

## Key Concepts
- **ClusterRole**: A logical grouping of PolicyRules that can be referenced as a unit by ClusterRoleBindings. Cluster-scoped (not namespaced).
- **ClusterRoleBinding**: References a ClusterRole and binds it to users, groups, or subjects. Can reference ClusterRoles in the same or global namespace.
- **Role**: A logical grouping of PolicyRules, namespaced equivalent of ClusterRole. Referenced by RoleBindings.
- **RoleBinding**: References a Role (same namespace or global) and binds it to users, groups, or subjects. Only has effect in its own namespace (except the master namespace, which has power in all namespaces).
- **RoleBindingRestriction**: Controls which subjects (users, groups, service accounts) are allowed to have rolebindings in a given namespace. If **any** RoleBindingRestriction matches a subject, rolebindings for that subject are allowed.
- All five objects are **Compatibility level 1** — stable within a major release for at least 12 months or 3 minor releases.
- These are the **OpenShift-native** authorization API (`authorization.openshift.io/v1`), not the upstream Kubernetes RBAC API.

## Commands and Syntax
No specific commands or configuration examples are provided on this reference page. These objects are typically managed via:
- `oc create clusterrolebinding`, `oc create rolebinding`
- `oc adm policy add-cluster-role-to-user`, `oc adm policy add-role-to-user`
- Direct YAML manifests using `apiVersion: authorization.openshift.io/v1`

## Relationships
- **ClusterRole ↔ ClusterRoleBinding**: ClusterRoleBindings reference ClusterRoles to grant cluster-wide permissions.
- **Role ↔ RoleBinding**: RoleBindings reference Roles to grant namespace-scoped permissions.
- **RoleBindingRestriction → RoleBinding**: Restrictions control which subjects can receive RoleBindings in a namespace.
- Related to Kubernetes RBAC (`rbac.authorization.k8s.io/v1`) — OpenShift syncs between the two systems.
- Connects to: SecurityContextConstraints, OAuth/authentication, project administration, and namespace management.

## Exam-Relevant Points
- **RoleBindings are namespace-scoped**; ClusterRoleBindings are cluster-scoped. The master namespace is an exception — its bindings have power across all namespaces.
- **RoleBindingRestriction** is an OpenShift-specific feature (not in upstream Kubernetes) that limits which subjects can receive role bindings in a namespace — important for multi-tenant security.
- A RoleBinding **can reference a ClusterRole** (not just a namespaced Role), which scopes the ClusterRole's permissions down to that namespace.
- Know the difference between `authorization.openshift.io/v1` (OpenShift-native) and `rbac.authorization.k8s.io/v1` (Kubernetes-native) RBAC APIs.
- All these objects are type `object` and Compatibility level 1 (stable API).

