---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/project_apis/projectrequest-project-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-project_apis-projectreque.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:28

## Overview
The ProjectRequest resource (`project.openshift.io/v1`) is the API object used to request the creation of a new project in OpenShift. It encapsulates the options needed to fully qualify a project request, including name, display name, and description. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **ProjectRequest** is distinct from a **Project** — it is the *request* to create a project, not the project itself
- It is an OpenShift-specific API (group `project.openshift.io`), not a core Kubernetes resource
- Object type is `object` with standard Kubernetes metadata
- Key fields beyond standard `apiVersion`, `kind`, and `metadata`:
  - `description` — description applied to the resulting project
  - `displayName` — human-readable display name for the project

## Commands and Syntax
**API Endpoint:** `/apis/project.openshift.io/v1/projectrequests`

| Method | Action |
|--------|--------|
| `GET`  | List ProjectRequest objects (returns `Status` object, not a list of requests) |
| `POST` | Create a new ProjectRequest (i.e., request a new project) |

**POST parameters:**
- `dryRun` — set to `All` to validate without persisting
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore`, `Warn` (default v1.23+), or `Strict`

**CLI equivalent:**
```bash
oc new-project <name> --display-name="Display Name" --description="Description"
```

**POST response codes:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

## Relationships
- **Project** — the ProjectRequest creates a Project resource upon approval
- **Project template** — cluster admins can configure a project request template that controls what resources are provisioned when a ProjectRequest is processed
- **Self-provisioning** — the `self-provisioner` cluster role binding allows authenticated users to create ProjectRequests; removing it disables self-service project creation
- **Namespaces** — each OpenShift Project corresponds to a Kubernetes Namespace with additional annotations

## Exam-Relevant Points
- `oc new-project` is the CLI command that creates a ProjectRequest under the hood
- The API group is `project.openshift.io/v1`, not core Kubernetes
- Administrators can restrict who can create projects by modifying the `self-provisioner` ClusterRoleBinding
- A custom project request template can be configured to control default resources (quotas, limit ranges, network policies) created with every new project
- The `displayName` and `description` fields are OpenShift-specific metadata not present on Kubernetes Namespaces
- `fieldValidation=Strict` will reject requests with unknown or duplicate fields

