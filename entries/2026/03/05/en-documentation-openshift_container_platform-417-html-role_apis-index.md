---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-role_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:39

## Overview
This is the landing page for the Role APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of role-related API objects. The page itself contains minimal content beyond navigation and metadata.

## Key Concepts
- **Role APIs** are a category of API objects in OpenShift Container Platform that govern role-based access control (RBAC).
- Role API objects define permissions and access controls within the cluster and namespaces.
- This is a **reference guide** (API specification), not a conceptual or procedural guide.
- Applies to OCP 4.17 (with versions available from 3.0 through 4.21).

## Commands and Syntax
No commands or syntax are provided on this index page. The detailed API object specifications are linked from sub-pages.

## Relationships
- **RBAC system**: Role APIs are the foundation of OpenShift's role-based access control, connecting to ClusterRole, Role, ClusterRoleBinding, and RoleBinding objects.
- **Security and authorization**: Directly related to who can perform what actions on which resources.
- **User and Group APIs**: Role bindings reference users, groups, and service accounts.
- **OAuth and authentication**: Roles are enforced after authentication determines identity.

## Exam-Relevant Points
- Role APIs are a distinct API category in OpenShift — know that roles are managed as API objects (not just CLI abstractions).
- Understand the difference between namespace-scoped **Role/RoleBinding** and cluster-scoped **ClusterRole/ClusterRoleBinding**.
- The API reference covers the full specification of these objects, which is relevant for writing custom role definitions in YAML.

