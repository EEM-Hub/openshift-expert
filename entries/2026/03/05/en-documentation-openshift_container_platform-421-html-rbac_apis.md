---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/rbac_apis
source: sources/en-documentation-openshift_container_platform-421-html-rbac_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:55

## Overview
This is the reference landing page for the RBAC (Role-Based Access Control) API objects in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of all RBAC-related API resources that OpenShift exposes for managing authorization and access control.

## Key Concepts
- **RBAC APIs** are the Kubernetes and OpenShift API objects used to define and enforce access control policies.
- Core RBAC API objects include:
  - **ClusterRole** / **Role** — define sets of permissions (verbs on resources) at cluster or namespace scope
  - **ClusterRoleBinding** / **RoleBinding** — bind roles to users, groups, or service accounts
  - **RoleBindingRestriction** (OpenShift-specific) — restricts which subjects can be bound to roles in a namespace
- OpenShift extends upstream Kubernetes RBAC with additional API objects and default roles.
- RBAC APIs live under the `rbac.authorization.k8s.io/v1` API group (Kubernetes) and `authorization.openshift.io/v1` (OpenShift extensions).

## Commands and Syntax
```bash
# List cluster roles
oc get clusterroles

# Describe a specific cluster role
oc describe clusterrole admin

# Create a role binding
oc create rolebinding my-binding --clusterrole=edit --user=developer -n my-project

# View role bindings in a namespace
oc get rolebindings -n my-project

# Add a role to a user (OpenShift shorthand)
oc adm policy add-role-to-user edit developer -n my-project

# Add a cluster role to a user
oc adm policy add-cluster-role-to-user cluster-admin admin-user
```

## Relationships
- **Authentication APIs** — RBAC controls what authenticated identities can do; authentication determines *who* the user is.
- **Security Context Constraints (SCCs)** — complement RBAC by controlling pod-level security privileges.
- **Projects/Namespaces** — Roles and RoleBindings are scoped to namespaces; ClusterRoles/ClusterRoleBindings are cluster-wide.
- **Service Accounts** — often subjects in RoleBindings, granting workloads specific permissions.
- **OAuth / Identity Providers** — provide the users and groups that RBAC policies reference.

## Exam-Relevant Points
- **Role vs ClusterRole**: Roles are namespace-scoped; ClusterRoles are cluster-scoped but can be bound at namespace level via RoleBindings.
- **Default ClusterRoles**: `admin`, `edit`, `view`, `cluster-admin`, `self-provisioner` — know what each grants.
- **RoleBindingRestriction** is an OpenShift-specific resource not found in upstream Kubernetes.
- `oc adm policy` commands are the primary way to manage role assignments on the exam.
- A **ClusterRoleBinding** grants permissions across all namespaces; a **RoleBinding** referencing a ClusterRole grants those permissions only within the binding's namespace.
- Removing `self-provisioner` ClusterRoleBinding from `system:authenticated:oauth` prevents users from creating their own projects.

