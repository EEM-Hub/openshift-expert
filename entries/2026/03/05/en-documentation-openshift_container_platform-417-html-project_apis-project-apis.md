---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/project_apis/project-apis
source: sources/en-documentation-openshift_container_platform-417-html-project_apis-project-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:28

## Overview
This page covers the Project APIs in OpenShift Container Platform 4.17, specifically the `Project` and `ProjectRequest` resources under the `project.openshift.io/v1` API group. Projects are OpenShift's unit of isolation and collaboration, serving as an enhanced alternative to Kubernetes namespaces.

## Key Concepts
- **Projects are the unit of isolation and collaboration** in OpenShift — they control membership, resource quotas, and security controls.
- **Project roles**: administrators (set membership), editors (create/manage resources), viewers (see but not access running containers).
- **Projects vs Namespaces**: A project is an alternative representation of a Kubernetes namespace. Projects are editable by end users; namespaces are not.
- **Quota restrictions**: Project administrators cannot alter their own quotas — only cluster administrators can.
- **Listing/watching projects** returns only projects where the user has the reader role.
- **Direct project creation** is typically restricted to administrators; end users should use `ProjectRequest`.
- **ProjectRequest** (`project.openshift.io/v1`) is the resource end users use to request new projects.
- **Compatibility level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases.

## Commands and Syntax
- API Group: `project.openshift.io/v1`
- Resources: `Project`, `ProjectRequest`
- Both are of type `object`
- End users create projects via the `ProjectRequest` resource (e.g., `oc new-project` which uses this API under the hood)

## Relationships
- **Kubernetes Namespaces**: Projects map 1:1 to namespaces but add OpenShift-specific features (editability, RBAC roles, self-service request workflow).
- **Resource Quotas**: Projects have associated quotas managed by cluster admins.
- **RBAC**: Project roles (admin, edit, view) tie into OpenShift's role-based access control system.
- **Self-provisioning**: The `ProjectRequest` mechanism connects to the self-provisioner cluster role and project request template.

## Exam-Relevant Points
- Projects are OpenShift's wrapper around Kubernetes namespaces — they are editable by end users, namespaces are not.
- Three project roles: **admin** (membership), **edit** (resources), **view** (read-only, no container access).
- Project admins **cannot** change their own quotas — only **cluster admins** can.
- End users create projects via **ProjectRequest**, not direct Project creation.
- Listing projects is scoped to the user's reader role — users only see projects they have access to.

