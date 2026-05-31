---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/role_apis
source: sources/en-documentation-openshift_container_platform-421-html-role_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:56

## Overview
This is the landing page for the Role APIs reference guide in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of role-related API objects. The page itself contains minimal content beyond navigation and framing.

## Key Concepts
- **Role APIs** are a category of API objects in OpenShift Container Platform that govern role-based access control (RBAC).
- This is a **reference guide** (API specification), not a conceptual or procedural doc — it documents the API object schemas.
- Role API objects define **what actions are permitted** and **who can perform them** within the cluster and namespaces.
- Key Role API objects in OpenShift typically include:
  - **Role** — namespace-scoped set of permissions (rules)
  - **ClusterRole** — cluster-scoped set of permissions
  - **RoleBinding** — binds a Role to users/groups/service accounts within a namespace
  - **ClusterRoleBinding** — binds a ClusterRole cluster-wide
  - OpenShift-specific extensions to Kubernetes RBAC may also appear here

## Commands and Syntax
No commands or configuration syntax are present on this landing page. The detailed API specs (fields, types, required/optional) would be in the sub-pages.

## Relationships
- **RBAC and Security**: Role APIs are the foundation of OpenShift's role-based access control system, connecting to authentication, authorization, and security context constraints (SCCs).
- **User and Group APIs**: Role bindings reference subjects (users, groups, service accounts) defined through User/Group/ServiceAccount APIs.
- **Project/Namespace APIs**: Roles and RoleBindings are scoped to namespaces (projects in OpenShift).
- **OAuth and Identity APIs**: Authentication determines *who* the user is; Role APIs determine *what they can do*.
- **Operator APIs**: Many operators create ClusterRoles and ClusterRoleBindings as part of their installation.

## Exam-Relevant Points
- Understand the difference between **Role** (namespace-scoped) and **ClusterRole** (cluster-scoped).
- Understand the difference between **RoleBinding** and **ClusterRoleBinding** — a ClusterRoleBinding grants permissions cluster-wide, while a RoleBinding can reference a ClusterRole but only grants permissions within its namespace.
- Know that OpenShift ships with **default ClusterRoles** such as `admin`, `edit`, `view`, `cluster-admin`, `self-provisioner`.
- Role APIs are part of the `rbac.authorization.k8s.io/v1` API group (inherited from Kubernetes).
- Be able to identify which API object to use for a given access control scenario.

