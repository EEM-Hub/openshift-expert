---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:24

## Overview
This is the reference landing page for OpenShift Container Platform 4.17 Authorization API objects. It serves as an index to the detailed specifications of all authorization-related API resources in OpenShift.

## Key Concepts
- **Authorization APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., networking, storage, workloads)
- These APIs govern **access control** — determining who can do what within a cluster
- The authorization API group covers the Kubernetes and OpenShift-specific resources that enforce RBAC and permissions
- Available across OCP versions from 3.x through 4.17+

## Commands and Syntax
No specific commands or syntax provided on this index page. Authorization API objects are typically interacted with via:
```bash
oc api-resources --api-group=authorization.openshift.io
oc api-resources --api-group=rbac.authorization.k8s.io
```

## Relationships
- **RBAC resources**: Roles, ClusterRoles, RoleBindings, ClusterRoleBindings are core authorization API objects
- **OpenShift-specific authorization**: SubjectAccessReview, LocalSubjectAccessReview, SelfSubjectAccessReview, SelfSubjectRulesReview
- Connects to **Authentication APIs** (authn establishes identity; authz determines permissions)
- Relates to **Security Context Constraints (SCCs)** which control pod-level permissions
- Ties into **OAuth and identity providers** for determining user/group membership used in bindings

## Exam-Relevant Points
- Authorization APIs are a **separate API group** from authentication — know the distinction
- OpenShift extends Kubernetes RBAC with additional authorization API objects (e.g., `authorization.openshift.io` group)
- Understanding which API objects fall under "authorization" vs other categories is testable
- The authorization API reference covers OCP-specific objects beyond standard Kubernetes RBAC

