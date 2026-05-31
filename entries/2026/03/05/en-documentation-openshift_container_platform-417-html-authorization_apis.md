---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:27

## Overview
This is the reference landing page for OpenShift Container Platform 4.17 Authorization API objects. It serves as an index to detailed specifications for all authorization-related API resources. The page itself contains minimal content, acting as an entry point to the individual API object documentation.

## Key Concepts
- **Authorization APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., networking, storage, workloads)
- These APIs govern **access control** — who can do what within the cluster
- The documentation covers API object specifications (fields, status, spec structures) rather than usage guides
- Available across many OCP versions (3.x through 4.17), indicating authorization is a long-standing, stable API surface

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The individual sub-pages (linked from here) contain the actual API object specs, typically including:
- `oc api-resources --api-group=authorization.openshift.io` — to list authorization API resources
- `oc explain <resource>` — to inspect fields of a specific authorization API object

## Relationships
- **RBAC** — Authorization APIs underpin Role, ClusterRole, RoleBinding, and ClusterRoleBinding objects
- **Authentication APIs** — Authorization depends on authentication (identity must be established before access decisions)
- **Security Context Constraints (SCCs)** — Related authorization mechanism specific to OpenShift
- **OAuth / ServiceAccounts** — Token-based identities that authorization policies evaluate
- **SubjectAccessReview / SelfSubjectAccessReview** — API objects for programmatically checking permissions

## Exam-Relevant Points
- Know that OpenShift has its **own authorization API group** (`authorization.openshift.io`) in addition to Kubernetes-native RBAC (`rbac.authorization.k8s.io`)
- Authorization APIs are **cluster-scoped and namespace-scoped** depending on the resource (ClusterRole vs Role)
- Understanding the distinction between **API reference documentation** and **task-based documentation** — the exam may reference specific API fields
- Authorization is a core exam domain: expect questions on roles, bindings, and access reviews

