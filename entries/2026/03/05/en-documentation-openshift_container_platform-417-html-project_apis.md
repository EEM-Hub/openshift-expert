---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/project_apis
source: sources/en-documentation-openshift_container_platform-417-html-project_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:28

## Overview
This is the landing page for the Project APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of project-related API objects. The page itself contains minimal content beyond navigation and metadata.

## Key Concepts
- **Project APIs** are a category of API objects in OpenShift Container Platform that deal with project-level resources
- Projects in OpenShift are the primary unit of multi-tenancy and resource isolation (extending Kubernetes namespaces)
- Key project API objects include:
  - **Project** — the OpenShift wrapper around a Kubernetes namespace, adding annotations for display name, description, and requesting user
  - **ProjectRequest** — used to request creation of a new project (triggers the project request template)
- Project APIs are OpenShift-specific extensions (not present in upstream Kubernetes)

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Typical interactions:
```bash
# List projects
oc get projects

# Create a project via ProjectRequest
oc new-project <name> --display-name="Display Name" --description="Description"

# View project API details
oc explain project
oc explain projectrequest
```

## Relationships
- **Namespaces (Kubernetes)** — Projects extend namespaces with additional metadata and RBAC defaults
- **RBAC / RoleBindings** — Project creation automatically creates role bindings based on the project request template
- **Project Request Template** — Admins can customize what resources are created when a new project is provisioned
- **Self-provisioning** — Controlled by the `self-provisioners` cluster role binding; determines whether users can create their own projects

## Exam-Relevant Points
- Projects are the OpenShift equivalent of Kubernetes namespaces with additional features (display name, description, default RBAC)
- `oc new-project` uses the ProjectRequest API, not direct Project creation
- Cluster admins can restrict project self-provisioning by removing the `self-provisioners` cluster role binding
- The default project request template can be customized to inject default network policies, resource quotas, and limit ranges into every new project
- The API group for project resources is `project.openshift.io/v1`

