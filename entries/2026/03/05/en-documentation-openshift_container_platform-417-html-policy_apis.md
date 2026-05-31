---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/policy_apis
source: sources/en-documentation-openshift_container_platform-417-html-policy_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:25

## Overview
This is the landing page for the Policy APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of policy-related API objects. The page itself contains minimal content beyond navigation and framing.

## Key Concepts
- **Policy APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., networking, storage, security).
- Policy APIs govern access control, authorization, and resource usage constraints within the cluster.
- This is a **reference guide**, meaning it documents API object schemas and fields rather than conceptual explanations or tutorials.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The actual API object definitions (specs, fields, status) are in the sub-pages.

## Relationships
- **API groups**: Policy APIs sit alongside other OpenShift API categories (Security APIs, Networking APIs, Storage APIs, etc.).
- **RBAC and Authorization**: Policy APIs connect to role-based access control, defining what actions subjects can perform on resources.
- **Admission Control**: Policies often interact with admission controllers that enforce constraints at the API server level.
- **Cluster Administration**: Policy objects are primarily managed by cluster admins to enforce governance across namespaces and workloads.

## Exam-Relevant Points
- Know that OpenShift has a dedicated **Policy API group** distinct from upstream Kubernetes policy resources.
- Understand the difference between OpenShift-specific policy objects (e.g., `ClusterRole`, `ClusterRoleBinding`, `SecurityContextConstraints`) and upstream Kubernetes equivalents.
- Policy APIs are versioned alongside the platform — this reference covers **4.17**.
- Be aware that policy API objects control both **authentication/authorization** and **resource constraints** within the cluster.

