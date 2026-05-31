---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/common_object_reference
source: sources/en-documentation-openshift_container_platform-417-html-common_object_reference.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:45

## Overview
This is a landing/index page for the OpenShift Container Platform 4.17 Common Object Reference guide. It serves as the entry point to reference documentation for common API objects used across the OpenShift Authorization API. The page itself contains no substantive technical content beyond identifying the guide's scope.

## Key Concepts
- **Common API objects** are shared data structures referenced across multiple OpenShift APIs, particularly the Authorization API.
- This is a **reference guide**, not a conceptual or procedural document — it defines object schemas and fields.
- The Authorization API governs access control decisions in OpenShift (roles, role bindings, cluster roles, etc.).

## Commands and Syntax
No commands or configuration syntax are present on this index page. The actual API object definitions would be in the sub-pages.

## Relationships
- **Authorization API**: The common objects documented here are used by the Authorization API (RBAC resources like `Role`, `ClusterRole`, `RoleBinding`, `ClusterRoleBinding`, `SubjectAccessReview`, etc.).
- **Other API references**: Common objects (like `ObjectMeta`, `ListMeta`, `ObjectReference`, `LabelSelector`) are shared across many OpenShift/Kubernetes API groups.
- **RBAC and Security**: Directly related to how OpenShift enforces access control.

## Exam-Relevant Points
- Know that OpenShift has a formal **Authorization API** with well-defined common objects.
- Common API objects are **shared structures** reused across multiple API resources — understanding them helps interpret any OpenShift API resource definition.
- The reference covers **OCP 4.17** and the document versioning indicates API objects may differ across versions.

