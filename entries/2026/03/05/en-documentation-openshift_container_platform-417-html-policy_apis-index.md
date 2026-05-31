---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/policy_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-policy_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:24

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Policy APIs reference guide. It serves as an index to the detailed specifications of policy-related API objects. The page itself contains no substantive technical content beyond introducing the section.

## Key Concepts
- **Policy APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., Security, Network, Storage).
- Policy APIs govern how policies (access control, resource constraints, network rules, etc.) are defined and enforced within the cluster.
- This is a **reference guide**, meaning it provides API object schemas and field-level specifications rather than conceptual or procedural guidance.

## Commands and Syntax
No commands or configuration syntax are provided on this page (it is an index page only).

## Relationships
- **API groups**: Policy APIs sit alongside other OpenShift API categories (Security APIs, Network APIs, OAuth APIs, etc.).
- **RBAC and Authorization**: Policy APIs interact closely with role-based access control and security context constraints.
- **Admission Controllers**: Many policy API objects are enforced through admission webhooks and controllers.
- **Versioning**: Available across OCP versions 3.x through 4.17, indicating long-standing stability in the policy API surface.

## Exam-Relevant Points
- Know that OpenShift organizes its APIs into distinct categories, and **Policy APIs** is one such category.
- Policy API objects have detailed specifications (fields, types, defaults) that can be referenced for precise configuration.
- Understanding the distinction between policy APIs and security APIs (e.g., SecurityContextConstraints vs. NetworkPolicy) is important for exam scenarios involving access control and workload isolation.

