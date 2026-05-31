---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/project_apis/project-project-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-project_apis-project-proj.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:28

## Overview
The Project resource (`project.openshift.io/v1`) is OpenShift's unit of isolation and collaboration, serving as an alternative representation of a Kubernetes namespace. Projects provide membership management, resource quotas, and security controls. Unlike namespaces, projects are exposed as editable to end users and support role-based access (administrators, editors, viewers).

## Key Concepts
- **Project vs Namespace**: A Project is OpenShift's user-facing wrapper around a Kubernetes namespace. Namespaces are not directly editable by end users; Projects are.
- **Roles within a Project**: Administrators (set membership), Editors (create/manage resources), Viewers (see but not access running containers).
- **Quota restrictions**: Project administrators cannot alter their own quotas — only cluster administrators can.
- **Visibility**: Listing/watching projects returns only projects where the user has the reader role.
- **Project creation**: Direct creation is typically restricted to administrators; end users should use the `requestproject` resource instead.
- **Lifecycle phases**: `Active` (available for use) or `Terminating` (undergoing graceful termination).
- **Finalizers**: Opaque list of values that must be empty before a project can be permanently removed from storage.
- **Compatibility level 1**: Stable within a major release for minimum 12 months or 3 minor releases.

## Commands and Syntax
**API Group**: `project.openshift.io/v1`

| Endpoint | Methods | Purpose |
|----------|---------|---------|
| `/apis/project.openshift.io/v1/projects` | GET, POST | List/watch or create projects |
| `/apis/project.openshift.io/v1/projects/{name}` | GET, PUT, PATCH, DELETE | CRUD on a specific project |
| `/apis/project.openshift.io/v1/watch/projects` | GET | Watch project list (deprecated) |
| `/apis/project.openshift.io/v1/watch/projects/{name}` | GET | Watch single project (deprecated) |

**Key parameters**:
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject bad requests)

**Project spec structure**:
```yaml
apiVersion: project.openshift.io/v1
kind: Project
metadata: { ... }
spec:
  finalizers: []    # list of strings
status:
  phase: Active     # or Terminating
  conditions: []    # NamespaceCondition array
```

## Relationships
- **Kubernetes Namespaces**: Projects wrap namespaces with additional user-facing editability and RBAC semantics.
- **ProjectRequest**: End users create projects via the `requestproject` resource rather than creating Project objects directly.
- **ResourceQuotas**: Projects enforce quotas on consumed resources; quota management is a cluster-admin function.
- **RBAC / Roles**: Project roles (admin, edit, view) map to OpenShift's role-based access control system.

## Exam-Relevant Points
- A Project is OpenShift's alternative to a Kubernetes namespace — editable by end users, while namespaces are not.
- End users create projects via `oc new-project` / `requestproject`, not by directly creating Project objects.
- Project admins **cannot** modify their own quotas; only **cluster admins** can.
- Three project roles: **admin** (membership), **editor** (resources), **viewer** (read-only, no container access).
- Project status phase is either **Active** or **Terminating**.
- The watch endpoints are **deprecated** — use the `watch` query parameter on list operations instead.
- `fieldValidation=Strict` rejects requests with unknown or duplicate fields (important for API hygiene).

