---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/localresourceaccessreview-authorization-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-localr.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:25

## Overview
LocalResourceAccessReview is an OpenShift-specific authorization API resource (`authorization.openshift.io/v1`) that allows querying which users and groups are authorized to perform a specified action within a particular namespace. It is a Compatibility Level 1 resource, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts
- **Purpose**: Determines *who* (users and groups) can perform a specific action on a specific resource in a given namespace
- **Namespace-scoped**: Unlike `ResourceAccessReview` (cluster-wide), this is scoped to a particular namespace
- **Request-only resource**: You POST a review request describing an action; the response lists authorized users/groups
- **Required fields**: `namespace`, `verb`, `resourceAPIGroup`, `resourceAPIVersion`, `resource`, `resourceName`, `path`, `isNonResourceURL`
- **Supported verbs**: `get`, `list`, `watch`, `create`, `update`, `delete`
- **Non-resource URLs**: Can also check access to non-resource URL paths (outside the resource hierarchy) via `isNonResourceURL` and `path` fields
- **API group**: `authorization.openshift.io/v1` — this is an OpenShift-specific API, not the upstream Kubernetes `authorization.k8s.io` API

## Commands and Syntax

**API Endpoint:**
```
POST /apis/authorization.openshift.io/v1/namespaces/{namespace}/localresourceaccessreviews
```

**Example request body structure:**
```json
{
  "apiVersion": "authorization.openshift.io/v1",
  "kind": "LocalResourceAccessReview",
  "namespace": "my-project",
  "verb": "create",
  "resource": "pods",
  "resourceAPIGroup": "",
  "resourceAPIVersion": "v1",
  "resourceName": "",
  "path": "",
  "isNonResourceURL": false
}
```

**Query parameters:**
- `dryRun` — set to `All` to validate without persisting
- `fieldValidation` — `Ignore` (default pre-v1.23), `Warn` (default v1.23+), or `Strict`

**Response codes:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

## Relationships
- **LocalResourceAccessReview vs ResourceAccessReview**: Local is namespace-scoped; `ResourceAccessReview` is cluster-scoped
- **LocalResourceAccessReview vs LocalSubjectAccessReview**: LocalResourceAccessReview asks "who can do X?"; `LocalSubjectAccessReview` asks "can user Y do X?"
- **RBAC connection**: Results reflect the effective RBAC policies (Roles, RoleBindings, ClusterRoles, ClusterRoleBindings)
- **OpenShift-specific**: Part of the `authorization.openshift.io` API group, complementing the upstream Kubernetes `SubjectAccessReview` in `authorization.k8s.io`
- **CLI equivalent**: `oc adm policy who-can <verb> <resource> -n <namespace>` uses this API under the hood

## Exam-Relevant Points
- LocalResourceAccessReview answers **"who can do this?"** within a namespace — distinguish from SubjectAccessReview which answers **"can this user do this?"**
- The API group is `authorization.openshift.io/v1` (OpenShift-specific, not upstream Kubernetes)
- It is **namespace-scoped** — the namespace is part of the URL path
- The only HTTP method supported is **POST** (it's a create-only subresource)
- Know the distinction: `LocalResourceAccessReview` (namespace) vs `ResourceAccessReview` (cluster-wide)
- Compatibility Level 1 = stable API guaranteed for 12 months or 3 minor releases

