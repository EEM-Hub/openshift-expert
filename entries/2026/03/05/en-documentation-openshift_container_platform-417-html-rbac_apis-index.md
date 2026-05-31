---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/rbac_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-rbac_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:33

## Overview
This is the landing page for the RBAC (Role-Based Access Control) APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed API object specifications for RBAC resources but contains minimal substantive content itself.

## Key Concepts
- **RBAC APIs** are a distinct API group in OpenShift Container Platform, separate from other API categories (Security, Network, etc.)
- OpenShift exposes RBAC as structured API objects with formal specifications
- RBAC APIs govern access control across the cluster — determining who can do what on which resources
- The reference covers OpenShift-specific RBAC API objects (which extend Kubernetes-native RBAC)

## Commands and Syntax
No commands or configuration syntax are provided on this index page. The detailed API object specs (Roles, ClusterRoles, RoleBindings, ClusterRoleBindings, etc.) are linked from here.

## Relationships
- **Kubernetes RBAC**: OpenShift RBAC APIs build on top of Kubernetes-native RBAC (Roles, ClusterRoles, RoleBindings, ClusterRoleBindings)
- **Security APIs**: Closely related — SCCs (SecurityContextConstraints) complement RBAC by controlling pod-level permissions
- **OAuth/Authentication**: RBAC authorizes actions after authentication establishes identity
- **Projects/Namespaces**: RBAC bindings are scoped to namespaces (projects) or cluster-wide
- **Operator APIs**: Many operators define custom roles and bindings for their managed resources

## Exam-Relevant Points
- RBAC APIs are a first-class API group in OpenShift — know that they exist as formal API objects, not just CLI abstractions
- Understand the distinction between namespace-scoped RBAC objects (Role, RoleBinding) and cluster-scoped ones (ClusterRole, ClusterRoleBinding)
- OpenShift adds additional default ClusterRoles beyond Kubernetes defaults (e.g., `admin`, `edit`, `view`, `cluster-admin`, `self-provisioner`)
- The RBAC API reference is versioned per OCP release (4.17 here) — API objects may differ across versions

