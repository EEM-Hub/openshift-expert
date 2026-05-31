---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/common_object_reference
source: sources/en-documentation-openshift_container_platform-421-html-common_object_reference.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:37

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Common Object Reference, which serves as a reference guide for common API objects used across the OpenShift Authorization API. The page itself contains no substantive technical content — it is an index/entry point to the full multi-page or single-page reference documentation.

## Key Concepts
- **Common API objects** are shared data structures referenced by multiple OpenShift APIs, particularly the Authorization API.
- These objects are "common" because they appear across different API groups rather than belonging to a single resource type.
- The reference covers OpenShift Container Platform **4.21** (with versions available back to 3.0).

## Commands and Syntax
No commands or configuration syntax are present on this landing page. The actual API object definitions (fields, types, descriptions) would be in the linked sub-pages.

## Relationships
- **Authorization API**: The common objects documented here are primarily used by the Authorization API (Roles, RoleBindings, ClusterRoles, etc.).
- **Kubernetes API primitives**: Common objects typically include standard Kubernetes types like `ObjectMeta`, `TypeMeta`, `ObjectReference`, `LabelSelector`, and `Status` that are reused across many API resources.
- **Other API groups**: These shared objects are referenced by Builds, DeploymentConfigs, Routes, and other OpenShift-specific resources.

## Exam-Relevant Points
- Understanding that OpenShift extends the Kubernetes API with its own object types and shares common object structures across API groups.
- The Authorization API is a key OpenShift API group — know that it governs RBAC and access control.
- API object references are versioned per OpenShift release — API fields and structures can change between versions.

