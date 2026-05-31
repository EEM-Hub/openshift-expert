---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/authorization_apis
source: sources/en-documentation-openshift_container_platform-421-html-authorization_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:35

## Overview
This is the reference landing page for OpenShift Container Platform 4.21 Authorization API objects. It serves as an index to detailed specifications for all authorization-related API resources. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- **Authorization APIs** are a distinct API group in OpenShift Container Platform, separate from authentication APIs
- These APIs define the objects that control **what actions users and service accounts can perform** within the cluster
- OpenShift extends Kubernetes RBAC with additional authorization API objects specific to the platform
- The authorization API group covers resources like Roles, ClusterRoles, RoleBindings, ClusterRoleBindings, and OpenShift-specific resources like SubjectAccessReviews and SelfSubjectRulesReviews

## Commands and Syntax
No commands or syntax provided on this index page. Individual API object pages would contain `oc` CLI usage and YAML/JSON specifications.

## Relationships
- **Authentication APIs** — authorization depends on authentication; a user must first be identified before access decisions are made
- **RBAC (Role-Based Access Control)** — authorization APIs implement RBAC policies
- **Security Context Constraints (SCCs)** — related authorization mechanism controlling pod-level permissions
- **OAuth / Identity Providers** — upstream of authorization; determine who the user is
- **Projects/Namespaces** — authorization is often scoped to namespaces via RoleBindings

## Exam-Relevant Points
- Know that OpenShift has a dedicated **Authorization API group** distinct from core Kubernetes RBAC objects
- Understand the difference between **authentication** (who you are) and **authorization** (what you can do)
- Authorization APIs are versioned and documented per OCP release (this covers **4.21**)
- Be familiar with the key authorization API objects: Role, ClusterRole, RoleBinding, ClusterRoleBinding, SubjectAccessReview, LocalSubjectAccessReview, SelfSubjectAccessReview, SelfSubjectRulesReview

