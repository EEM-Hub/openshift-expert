---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/role_apis/role-authorization-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-role_apis-role-authorizat.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:40



## Overview
This page documents the **Role** resource in the `authorization.openshift.io/v1` API group for OpenShift Container Platform 4.17. A Role is a namespace-scoped logical grouping of PolicyRules that can be referenced by RoleBindings to grant permissions. It is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts
- **Role** is a namespace-scoped resource that groups PolicyRules into a referenceable unit
- A Role's only required field is `rules` — an array of PolicyRule objects
- **PolicyRule** describes what actions are allowed but does **not** specify who the rule applies to or which namespace — that's the job of RoleBindings
- Each PolicyRule requires `verbs` and `resources` fields
- `apiGroups`: if empty, both Kubernetes and OpenShift API groups are assumed
- `nonResourceURLs`: supports partial URL paths with `*` wildcards, but only as the final path segment
- `resourceNames`: optional whitelist; empty means "all allowed"
- This is the **OpenShift-specific** Role API (`authorization.openshift.io/v1`), distinct from the Kubernetes RBAC `rbac.authorization.k8s.io/v1` Role

## Commands and Syntax
**API Endpoints:**
- `GET /apis/authorization.openshift.io/v1/roles` — list all Roles cluster-wide
- `GET /apis/authorization.openshift.io/v1/namespaces/{namespace}/roles` — list Roles in a namespace
- `POST /apis/authorization.openshift.io/v1/namespaces/{namespace}/roles` — create a Role
- `GET/PUT/PATCH/DELETE /apis/authorization.openshift.io/v1/namespaces/{namespace}/roles/{name}` — CRUD on a specific Role

**Common parameters:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`; default changed to `Warn` in v1.23+)

## Relationships
- **RoleBindings** reference Roles to assign permissions to users/groups/service accounts
- **ClusterRole** is the cluster-scoped equivalent (not namespace-bound)
- The OpenShift `authorization.openshift.io/v1` API coexists with the Kubernetes `rbac.authorization.k8s.io/v1` RBAC API; OpenShift maps between them
- PolicyRules connect to **API groups**, **resources**, and **verbs** — the fundamental RBAC building blocks

## Exam-Relevant Points
- A Role is **namespace-scoped**; use ClusterRole for cluster-wide permissions
- The `rules` field is **required** on a Role object
- Each PolicyRule **requires** `verbs` and `resources`
- Empty `apiGroups` means both Kubernetes and OpenShift API groups are included
- `nonResourceURLs` wildcards (`*`) are only valid as the **final** path segment
- Empty `resourceNames` means **everything is allowed** (no restriction)
- The OpenShift authorization API (`authorization.openshift.io/v1`) is distinct from Kubernetes RBAC (`rbac.authorization.k8s.io/v1`)
- `fieldValidation=Strict` rejects requests with unknown or duplicate fields

