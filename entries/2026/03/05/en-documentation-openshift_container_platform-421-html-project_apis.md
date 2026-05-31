---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/project_apis
source: sources/en-documentation-openshift_container_platform-421-html-project_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:54

## Overview
This is a reference landing page for the Project APIs in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of project-related API objects. The page itself contains minimal content beyond navigation.

## Key Concepts
- **Project APIs** are a category of API objects in OpenShift Container Platform that deal with project-level resources
- Projects are OpenShift's extension of Kubernetes namespaces, providing multi-tenancy and access control boundaries
- The Project API group is distinct from other API groups (e.g., workload, network, security), indicating projects are a first-class concept in OpenShift

## Commands and Syntax
No commands or configuration syntax are provided on this landing page.

## Relationships
- **Namespaces (Kubernetes)**: OpenShift Projects wrap Kubernetes namespaces with additional metadata and policy
- **RBAC / Security APIs**: Projects interact with role bindings and security context constraints to enforce access control
- **Cluster Administration**: Project creation and management ties into cluster-level policies (e.g., ProjectRequestTemplate, self-provisioning)
- **Resource Quotas and LimitRanges**: Applied at the project level to constrain resource usage

## Exam-Relevant Points
- OpenShift **Projects** are the primary tenancy boundary — understand the difference between a Project and a Kubernetes Namespace
- The Project API is an **OpenShift-specific extension**, not a vanilla Kubernetes API
- Projects can be self-provisioned by users (controlled by the `self-provisioners` cluster role binding)
- `oc new-project`, `oc project`, and `oc projects` are key CLI commands for project management
- A `ProjectRequest` is the API object used when a user requests a new project (can be customized via `ProjectRequestTemplate`)

