---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/project_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-project_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:27

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Project APIs reference guide. It serves as an index to the API objects related to projects — the fundamental multi-tenancy unit in OpenShift. The page itself contains no substantive technical content beyond identifying the section.

## Key Concepts
- **Project APIs** are a distinct API group in OpenShift, separate from upstream Kubernetes Namespace APIs
- OpenShift uses **Projects** as its primary multi-tenancy boundary (extending Kubernetes Namespaces with additional metadata and policy)
- This is a **reference guide** — it documents API object specifications rather than conceptual explanations

## Commands and Syntax
No commands or syntax are present on this landing page. The actual API object definitions (e.g., `Project`, `ProjectRequest`) would be in the child pages.

## Relationships
- **Projects vs. Namespaces**: OpenShift Projects wrap Kubernetes Namespaces with additional features (display name, description, default node selectors, network policies)
- **RBAC**: Project APIs tie into Role-Based Access Control — users get access to projects via RoleBindings
- **Self-provisioning**: The `ProjectRequest` API allows users to create their own projects (controlled by the `self-provisioner` ClusterRole)
- **Resource Quotas and LimitRanges**: Applied at the project level to control resource consumption

## Exam-Relevant Points
- OpenShift **Projects** are the platform's multi-tenancy unit and extend Kubernetes Namespaces
- The Project API is an **OpenShift-specific extension** — not part of upstream Kubernetes
- Users interact with projects via `oc new-project`, `oc project`, and the `ProjectRequest` API
- Project self-provisioning can be enabled or disabled cluster-wide by modifying the `self-provisioner` ClusterRoleBinding
- Every project maps 1:1 to a Kubernetes Namespace, but not every Namespace is necessarily a Project

