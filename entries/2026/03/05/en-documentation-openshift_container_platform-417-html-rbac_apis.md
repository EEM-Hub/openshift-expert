---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/rbac_apis
source: sources/en-documentation-openshift_container_platform-417-html-rbac_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:35

## Overview
This is the landing page for the RBAC (Role-Based Access Control) APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed API object specifications for RBAC resources but contains no substantive technical content itself — the actual API details are in sub-pages.

## Key Concepts
- **RBAC APIs** are a distinct API group in OpenShift Container Platform, separate from core Kubernetes RBAC
- OpenShift extends Kubernetes RBAC with its own API objects (e.g., `ClusterRole`, `ClusterRoleBinding`, `Role`, `RoleBinding`, plus OpenShift-specific resources)
- The RBAC API objects have detailed specifications documented as part of the OpenShift API reference
- RBAC APIs are versioned alongside the platform (this covers OCP 4.17)

## Commands and Syntax
No commands or syntax provided on this index page. RBAC API objects are typically managed via:
```bash
oc get clusterroles
oc get clusterrolebindings
oc get roles -n <namespace>
oc get rolebindings -n <namespace>
oc adm policy add-cluster-role-to-user <role> <user>
oc adm policy add-role-to-user <role> <user> -n <namespace>
```

## Relationships
- **Kubernetes RBAC**: OpenShift RBAC builds on top of Kubernetes RBAC primitives (`Role`, `ClusterRole`, `RoleBinding`, `ClusterRoleBinding`)
- **Authentication**: RBAC works in conjunction with OAuth and identity providers to enforce authorization after authentication
- **Security Context Constraints (SCCs)**: Related but separate access control mechanism for pod security
- **Projects/Namespaces**: Role and RoleBinding resources are namespace-scoped; ClusterRole and ClusterRoleBinding are cluster-scoped

## Exam-Relevant Points
- RBAC APIs are a core OpenShift API group — know that OpenShift has its own RBAC API objects beyond standard Kubernetes
- Understanding the distinction between cluster-scoped and namespace-scoped RBAC resources is fundamental
- The RBAC API reference is separate from the general "how-to" RBAC documentation, which covers practical usage patterns

