---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/project-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-project-confi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:54



## Overview
The `Project` resource (`config.openshift.io/v1`) is a cluster-wide configuration object that controls project-related settings in OpenShift. Its canonical name is `cluster` (singleton), and it primarily governs the project request message shown to users and the template used when creating new projects via the `projectrequest` API. It is a Compatibility Level 1 resource (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts
- **Singleton resource**: The canonical name is `cluster` — there is only one Project config object per cluster.
- **API Group**: `config.openshift.io/v1` — this is a cluster config API, not the same as the `project.openshift.io/v1` Project resources that represent individual projects.
- **`spec.projectRequestMessage`**: A custom string displayed to users who are unable to request a project via the `projectrequest` endpoint (e.g., "Contact your admin at ...").
- **`spec.projectRequestTemplate`**: Points to a template (by name) in the `openshift-config` namespace that is used when creating projects via `projectrequest`. If unset, a default template is used.
- **`status`**: Holds observed cluster values; cannot be overridden by users.
- **Compatibility Level 1**: Guaranteed stable API within a major release.

## Commands and Syntax
```yaml
# Example: Customizing the Project config
apiVersion: config.openshift.io/v1
kind: Project
metadata:
  name: cluster
spec:
  projectRequestMessage: "To request a new project, contact your administrator at admin@example.com"
  projectRequestTemplate:
    name: my-custom-project-template   # Must exist in openshift-config namespace
```

**API Endpoints:**
- `GET /apis/config.openshift.io/v1/projects` — list Project objects
- `GET /apis/config.openshift.io/v1/projects/cluster` — read the cluster Project config
- `PATCH /apis/config.openshift.io/v1/projects/cluster` — partially update
- `PUT /apis/config.openshift.io/v1/projects/cluster` — replace
- `GET/PATCH/PUT .../projects/cluster/status` — status subresource

## Relationships
- **Project Request Template**: The referenced template must reside in the `openshift-config` namespace and defines default objects (ResourceQuotas, LimitRanges, RoleBindings, etc.) created with each new project.
- **ProjectRequest API** (`project.openshift.io/v1`): When users run `oc new-project`, it hits the projectrequest endpoint, which uses the template and message configured here.
- **Self-Provisioner ClusterRoleBinding**: Controls whether users can self-provision projects; the `projectRequestMessage` is what they see when denied.
- **Other `config.openshift.io/v1` resources**: Part of the same cluster configuration API group as OAuth, Ingress, DNS, etc.

## Exam-Relevant Points
- The Project config resource canonical name is always `cluster` (singleton pattern common to `config.openshift.io` resources).
- The custom project request template **must be in the `openshift-config` namespace**.
- If no `projectRequestTemplate` is specified, OpenShift uses a **default template**.
- `projectRequestMessage` is the mechanism for customizing what users see when they cannot create projects — commonly tested in admin scenarios.
- Know the difference between `config.openshift.io/v1 Project` (cluster config singleton) and `project.openshift.io/v1 Project` (individual project resources).

