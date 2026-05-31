---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/rbac_apis/rbac-apis
source: sources/en-documentation-openshift_container_platform-417-html-rbac_apis-rbac-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:34

## Overview
This page documents the four core RBAC (Role-Based Access Control) API resources in OpenShift Container Platform 4.17, all under the `rbac.authorization.k8s.io/v1` API group. These resources define roles (sets of permissions) and role bindings (associations between roles and subjects/users) at both cluster and namespace scope.

## Key Concepts
- **ClusterRole**: A cluster-scoped logical grouping of PolicyRules. Can be referenced by either a RoleBinding or ClusterRoleBinding. Not namespaced.
- **ClusterRoleBinding**: Binds a ClusterRole to subjects (users, groups, service accounts) at the cluster level. References but does not contain the ClusterRole.
- **Role**: A namespace-scoped logical grouping of PolicyRules. Can only be referenced by a RoleBinding within the same namespace.
- **RoleBinding**: Binds a Role (same namespace) or a ClusterRole (global) to subjects within a specific namespace. Only has effect in the namespace where it exists.
- All four resources are of type `object` in the API schema.
- A RoleBinding can reference a ClusterRole — this grants the ClusterRole's permissions but scoped to the RoleBinding's namespace.

## Commands and Syntax
No specific commands provided on this page (it is an API reference index). The API group for all resources is `rbac.authorization.k8s.io/v1`.

## Relationships
- **ClusterRole ↔ ClusterRoleBinding**: ClusterRoleBinding references a ClusterRole and grants cluster-wide permissions to subjects.
- **ClusterRole ↔ RoleBinding**: A RoleBinding can reference a ClusterRole, granting its permissions scoped to the RoleBinding's namespace.
- **Role ↔ RoleBinding**: RoleBinding references a Role within the same namespace.
- **PolicyRules**: The underlying permission rules that Roles and ClusterRoles group together.
- **Subjects**: Users, groups, or service accounts that are granted permissions via bindings.
- Connects to broader OpenShift security model: authentication, SCCs, and project/namespace isolation.

## Exam-Relevant Points
- Know the four RBAC resources and their scope: ClusterRole and ClusterRoleBinding are cluster-scoped; Role and RoleBinding are namespace-scoped.
- A **RoleBinding can reference a ClusterRole** — this is a common pattern to reuse cluster-level role definitions while restricting their effect to a single namespace.
- RoleBindings only have effect in the namespace where they exist.
- ClusterRoleBindings grant permissions across the entire cluster.
- All RBAC resources use the `rbac.authorization.k8s.io/v1` API group.
- Bindings reference roles but do **not contain** them — they are separate objects.

