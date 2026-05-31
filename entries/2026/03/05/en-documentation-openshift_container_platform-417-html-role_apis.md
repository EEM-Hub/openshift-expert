---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis
source: sources/en-documentation-openshift_container_platform-417-html-role_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:41

## Overview
This is the landing page for the Role APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of role-related API objects. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- **Role APIs** are a category of API objects in OpenShift Container Platform that govern role-based access control (RBAC).
- Role API objects define permissions and access control within the cluster and individual namespaces.
- This is a **reference guide**, meaning it documents API object specifications (fields, types, defaults) rather than conceptual explanations.
- Applies to OCP 4.17 (with versions available back to 3.0).

## Commands and Syntax
No commands or syntax are provided on this landing page. The detailed API object specs (fields, kinds, apiVersions) are in the sub-pages.

## Relationships
- **RBAC subsystem**: Role APIs are the foundation of OpenShift's role-based access control, connecting to ClusterRole, Role, ClusterRoleBinding, and RoleBinding objects.
- **Authorization**: Ties into the broader authorization model alongside Security Context Constraints (SCCs) and service accounts.
- **API groups**: Role API objects belong to the `rbac.authorization.k8s.io` (Kubernetes-native) and `authorization.openshift.io` (OpenShift-specific) API groups.
- **User and Group APIs**: Role bindings reference users, groups, and service accounts defined through those APIs.

## Exam-Relevant Points
- OpenShift uses **both** Kubernetes-native RBAC (`rbac.authorization.k8s.io`) and OpenShift-specific authorization APIs.
- Know the distinction between **Role** (namespace-scoped) and **ClusterRole** (cluster-scoped).
- Know the distinction between **RoleBinding** (namespace-scoped) and **ClusterRoleBinding** (cluster-scoped).
- Role APIs are a distinct API category in OpenShift's API taxonomy, separate from security, user, or config APIs.

