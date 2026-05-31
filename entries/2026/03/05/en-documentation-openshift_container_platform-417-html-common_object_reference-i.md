---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/common_object_reference/index
source: sources/en-documentation-openshift_container_platform-417-html-common_object_reference-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:45

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Common Object Reference guide, which serves as a reference for common API objects used across the OpenShift Authorization API. The page itself contains no substantive technical content — it is an index/entry point to the full multi-page reference.

## Key Concepts
- **Common API objects** are shared data structures referenced by multiple OpenShift APIs, particularly the Authorization API.
- These objects are "common" because they appear across different API groups rather than belonging to a single resource type.
- The reference covers OCP 4.17 and is maintained by the Red Hat OpenShift Documentation Team.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page.

## Relationships
- **Authorization API**: The abstract explicitly states these common objects relate to the Authorization API (Roles, RoleBindings, ClusterRoles, ClusterRoleBindings, etc.).
- **Kubernetes API primitives**: Common objects typically include foundational types like `ObjectMeta`, `TypeMeta`, `ObjectReference`, `LabelSelector`, and `Status` that underpin all Kubernetes/OpenShift resources.
- **RBAC and Security**: Closely tied to how OpenShift manages access control and policy.

## Exam-Relevant Points
- Understand that OpenShift extends the Kubernetes API with additional common objects, especially around authorization.
- Common API objects are shared building blocks — knowing their structure helps interpret any OpenShift resource manifest.
- The Authorization API is a distinct API group in OpenShift with its own set of objects beyond upstream Kubernetes RBAC.

---

**Note:** This source page is a table-of-contents stub with minimal content. The substantive API object definitions would be found in the linked multi-page or single-page versions of the full reference guide.

