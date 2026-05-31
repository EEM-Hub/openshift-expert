---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/projects
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-pro.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:35

## Overview
This page covers OpenShift Container Platform projects — the fundamental unit of multi-tenancy that allows communities of users to organize and manage resources in isolation. It details creating, viewing, deleting, and configuring projects, including project self-provisioning, custom project templates, and project request messages.

## Key Concepts
- A **project** allows a community of users to organize and manage their content in isolation from other communities
- Projects starting with `openshift-` and `kube-` are **default projects** reserved for cluster components; cannot be created with `oc new-project` (must use `oc adm new-project`)
- **Highly privileged projects**: `default`, `kube-public`, `kube-system`, `openshift`, `openshift-infra`, `openshift-node`, and projects with `openshift.io/run-level` label set to `0` or `1`
- Admission plugins (pod security admission, SCCs, cluster resource quotas, image reference resolution) **do not work** in highly privileged projects
- When deleting a project, status transitions from **Active** → **Terminating** → removed; no new content can be added during Terminating
- The **self-provisioner** role and **self-provisioners** cluster role binding control who can create projects; bound to `system:authenticated:oauth` by default
- Project creation is driven by a **project template** identified by `projectRequestTemplate` in the cluster's project configuration resource
- Template parameters: `PROJECT_NAME`, `PROJECT_DISPLAYNAME`, `PROJECT_DESCRIPTION`, `PROJECT_ADMIN_USER`, `PROJECT_REQUESTING_USER`
- The requesting user is automatically assigned the **admin** role for the new project (by default template)
- Project creation limits may be imposed by administrators

## Commands and Syntax

**Create a project:**
```bash
oc new-project <project_name> --description="<description>" --display-name="<display_name>"
```

**Create a project as admin (for openshift-/kube- prefixed):**
```bash
oc adm new-project <project_name>
```

**View projects / switch project:**
```bash
oc get projects
oc project <project_name>
```

**Check project status:**
```bash
oc status
```

**Delete a project:**
```bash
oc delete project <project_name>
```

**Impersonate a user for project creation:**
```bash
oc new-project <project> --as=<user> \
    --as-group=system:authenticated --as-group=system:authenticated:oauth
```

**Generate default project template:**
```bash
oc adm create-bootstrap-project-template -o yaml > template.yaml
```

**Load custom template (must be in openshift-config namespace):**
```bash
oc create -f template.yaml -n openshift-config
```

**Configure custom project template:**
```yaml
apiVersion: config.openshift.io/v1
kind: Project
metadata:
  name: cluster
spec:
  projectRequestTemplate:
    name: <template_name>
```

**Edit project config:**
```bash
oc edit project.config.openshift.io/cluster
```

**Disable self-provisioning:**
```bash
oc patch clusterrolebinding.rbac self-provisioners -p '{"subjects": null}'
# Then prevent auto-reset:
oc patch clusterrolebinding.rbac self-provisioners -p '{ "metadata": { "annotations": { "rbac.authorization.kubernetes.io/autoupdate": "false" } } }'
```

**Remove self-provisioner from specific group:**
```bash
oc adm policy remove-cluster-role-from-group self-provisioner system:authenticated:oauth
```

**Customize available roles in web console Project Access:**
```yaml
apiVersion: operator.openshift.io/v1
kind: Console
metadata:
  name: cluster
spec:
  customization:
    projectAccess:
      availableClusterRoles:
      - admin
      - edit
      - view
```

## Relationships
- **RBAC**: Projects tie directly to role bindings (admin, edit, view roles); self-provisioner cluster role controls project creation
- **Templates**: Project creation uses OpenShift templates; custom templates live in `openshift-config` namespace
- **Authentication**: `system:authenticated:oauth` group is the bootstrap group for self-provisioning
- **Namespaces**: Projects are OpenShift's extension of Kubernetes namespaces with additional metadata
- **Pod Security / SCCs**: Do not function in highly privileged projects
- **Cluster Resource Quotas**: Can limit project creation count per user
- **Console Operator**: `Console` resource (`operator.openshift.io`) controls available roles in web console

## Exam-Relevant Points
- Cannot create `openshift-*` or `kube-*` projects with `oc new-project`; must use `oc adm new-project`
- Default highly privileged projects list: `default`, `kube-public`, `kube-system`, `openshift`, `openshift-infra`, `openshift-node`
- To disable self-provisioning: remove subjects from `self-provisioners` binding AND set `rbac.authorization.kubernetes.io/autoupdate: "false"` to prevent auto-reset
- Custom project templates must be created in the `openshift-config` namespace
- Project config resource: `project.config.openshift.io/cluster`
- Impersonation requires `--as-group=system:authenticated --as-group=system:authenticated:oauth`
- The `self-provisioner` role is bound to `system:authenticated:oauth` by default
- Project deletion transitions: Active → Terminating → removed
- `oc status` gives a high-level overview of the current project

