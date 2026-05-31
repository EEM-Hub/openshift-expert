---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/resourceaccessreview-authorization-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-resour.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:25

## Overview
ResourceAccessReview is an OpenShift-specific authorization API resource (`authorization.openshift.io/v1`) that allows requesting a list of which users and groups are authorized to perform a specified action. It is a cluster-scoped review (not namespace-scoped) and is classified as Compatibility Level 1, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **Purpose**: Determines *who* (users and groups) can perform a given action, as opposed to determining *whether* a specific user can perform an action (which is what SubjectAccessReview does).
- **Cluster-scoped**: The endpoint has no namespace prefix — it operates at the cluster level.
- **Required fields**: `namespace`, `verb`, `resourceAPIGroup`, `resourceAPIVersion`, `resource`, `resourceName`, `path`, `isNonResourceURL`.
- **Verb values**: One of `get`, `list`, `watch`, `create`, `update`, `delete`.
- **Non-resource URLs**: Supports checking access to non-resource URL paths (outside the resource hierarchy) via `isNonResourceURL` and `path`.
- **OpenShift-specific**: This is an OpenShift extension (`authorization.openshift.io/v1`), not a upstream Kubernetes API.

## Commands and Syntax

**API Endpoint:**
```
POST /apis/authorization.openshift.io/v1/resourceaccessreviews
```

**Example body structure:**
```json
{
  "apiVersion": "authorization.openshift.io/v1",
  "kind": "ResourceAccessReview",
  "namespace": "my-namespace",
  "verb": "get",
  "resource": "pods",
  "resourceAPIGroup": "",
  "resourceAPIVersion": "v1",
  "resourceName": "",
  "path": "",
  "isNonResourceURL": false
}
```

**Query parameters:**
- `dryRun` — simulate without persisting (valid value: `All`)
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`)

**Response codes:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized.

## Relationships
- **LocalResourceAccessReview**: The namespace-scoped counterpart — checks who can perform an action within a specific namespace.
- **SubjectAccessReview / SelfSubjectAccessReview**: The inverse question — checks whether a *specific* user/subject can perform an action, rather than listing *all* authorized users.
- **RBAC (Roles, ClusterRoles, RoleBindings, ClusterRoleBindings)**: ResourceAccessReview evaluates the results of RBAC policies to produce its answer.
- **`oc adm policy who-can`**: The CLI command that likely uses this API under the hood to answer "who can perform action X on resource Y."

## Exam-Relevant Points
- ResourceAccessReview answers "who can do X?" — it returns users and groups authorized for a specific action.
- It is an OpenShift-specific API under `authorization.openshift.io/v1`, not a standard Kubernetes API.
- The API is cluster-scoped (no namespace in the URL path).
- Required fields include `verb`, `resource`, `namespace`, `resourceAPIGroup`, and `resourceAPIVersion`.
- Valid verbs are: `get`, `list`, `watch`, `create`, `update`, `delete`.
- Compatibility Level 1 means stable for 12 months or 3 minor releases minimum.

