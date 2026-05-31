---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/policy_apis
source: sources/en-documentation-openshift_container_platform-421-html-policy_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:54

## Overview
This is the reference landing page for Policy API objects in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of policy-related API resources. The page itself contains minimal content beyond navigation and framing.

## Key Concepts
- **Policy APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., Security, Networking, Storage).
- Policy APIs govern access control, authorization, and policy enforcement within the cluster.
- OpenShift maintains versioned API reference documentation; this covers version 4.21.
- Common Policy API objects in OpenShift include:
  - **PodDisruptionBudget** — controls voluntary disruptions to pods
  - **Eviction** — represents a request to evict a pod
  - OpenShift-specific policy CRDs related to security context constraints, network policies, and image policies

## Commands and Syntax
No commands or configuration syntax are provided on this index page.

## Relationships
- **Security APIs** — policy and security overlap (e.g., SecurityContextConstraints enforce pod security policy).
- **RBAC APIs** — Role, ClusterRole, RoleBinding, and ClusterRoleBinding work alongside policy APIs to enforce authorization.
- **Network APIs** — NetworkPolicy objects define network-level access policies.
- **Image APIs** — ImagePolicy controls which images can be pulled/run.
- **Admission Controllers** — policy APIs are often enforced through admission webhooks and built-in admission controllers.

## Exam-Relevant Points
- Know that OpenShift organizes its APIs into distinct groups; **Policy APIs** is one such group.
- Understand the difference between Kubernetes-native policy objects (PodDisruptionBudget, NetworkPolicy) and OpenShift-specific policy resources.
- Policy APIs are documented per OpenShift version — API objects may change between versions.
- This is a reference page; exam questions are more likely to test practical application of specific policy objects rather than the API reference structure itself.

