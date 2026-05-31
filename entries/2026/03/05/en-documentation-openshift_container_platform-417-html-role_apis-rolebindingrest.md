---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis/rolebindingrestriction-authorization-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-role_apis-rolebindingrest.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:41



## Overview
RoleBindingRestriction is an OpenShift-specific API resource (`authorization.openshift.io/v1`) that controls which subjects (users, groups, or service accounts) are allowed to have rolebindings within a given namespace. If any RoleBindingRestriction in a namespace matches a subject, rolebindings for that subject are permitted; otherwise they may be denied. It is a namespace-scoped security control for limiting RBAC binding permissions.

## Key Concepts
- **RoleBindingRestriction** is an OpenShift-specific resource (not upstream Kubernetes) under the `authorization.openshift.io/v1` API group
- It acts as an allowlist: if **any** RoleBindingRestriction in a namespace matches a subject, rolebindings on that subject are allowed
- The `.spec` field defines matchers for three subject types:
  - `userrestriction` — matches user subjects
  - `grouprestriction` — matches group subjects
  - `serviceaccountrestriction` — matches service account subjects
- Compatibility level 1: stable within a major release for minimum 12 months or 3 minor releases
- This is a namespace-scoped resource (created within a specific namespace)

## Commands and Syntax
**API Endpoints:**
- `GET /apis/authorization.openshift.io/v1/rolebindingrestrictions` — list all across namespaces
- `GET /apis/authorization.openshift.io/v1/namespaces/{namespace}/rolebindingrestrictions` — list in namespace
- `POST /apis/authorization.openshift.io/v1/namespaces/{namespace}/rolebindingrestrictions` — create
- `GET|PUT|PATCH|DELETE /apis/authorization.openshift.io/v1/namespaces/{namespace}/rolebindingrestrictions/{name}` — CRUD on specific resource

**Supported parameters on write operations:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (reject unknown/duplicate fields)

## Relationships
- **RBAC / RoleBindings**: RoleBindingRestriction governs which subjects can have RoleBindings in a namespace — it layers on top of standard RBAC
- **Namespaces**: Scoped to namespaces; controls authorization policy per-namespace
- **Users, Groups, ServiceAccounts**: The three subject types that restrictions can match against
- **authorization.openshift.io API group**: Sits alongside other OpenShift authorization resources like ClusterRole, ClusterRoleBinding, Role, RoleBinding in this API group

## Exam-Relevant Points
- RoleBindingRestriction is **OpenShift-specific** (`authorization.openshift.io/v1`), not a standard Kubernetes resource
- It restricts **who can be bound** via RoleBindings in a namespace — it does not restrict what roles can be assigned
- Matching logic is **permissive/OR**: if *any* RoleBindingRestriction matches a subject, the binding is allowed
- Three restriction types: `userrestriction`, `grouprestriction`, `serviceaccountrestriction`
- It is **namespace-scoped**, not cluster-scoped
- This is a security hardening mechanism to prevent unauthorized users from being granted roles in sensitive namespaces

