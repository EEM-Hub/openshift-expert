---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/localsubjectaccessreview-authorization-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-locals.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:25



## Overview
LocalSubjectAccessReview is a Kubernetes authorization API resource (`authorization.k8s.io/v1`) that checks whether a user or group can perform a specific action within a given namespace. It is namespace-scoped, making it easier to grant namespace-level policies that include permissions checking.

## Key Concepts
- **Namespace-scoped authorization check**: Unlike `SubjectAccessReview` (cluster-scoped), `LocalSubjectAccessReview` operates within a specific namespace
- **Spec is required**: The `spec` field is the only required field and describes the access request
- **Two attribute types** (exactly one must be set):
  - `resourceAttributes` — for resource requests (e.g., can user X get pods?)
  - `nonResourceAttributes` — for non-resource requests (e.g., can user X access /healthz?)
- **Status fields**:
  - `allowed` (required boolean) — whether the action would be permitted
  - `denied` (optional boolean) — explicit denial; if both `allowed` and `denied` are false, the authorizer has no opinion
  - `evaluationError` — indicates an error during the check, but authorization may still proceed
  - `reason` — explains why access was allowed or denied
- The `user` field without `groups` is interpreted as "what if user were not a member of any groups"
- Wildcard `"*"` can be used for group, resource, verb, and version fields to mean "all"

## Commands and Syntax
**API Endpoint:**
```
POST /apis/authorization.k8s.io/v1/namespaces/{namespace}/localsubjectaccessreviews
```

**Query parameters:** `dryRun`, `fieldValidation` (Ignore/Warn/Strict)

**Response codes:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

**Example spec structure:**
```yaml
apiVersion: authorization.k8s.io/v1
kind: LocalSubjectAccessReview
metadata:
  namespace: my-namespace
spec:
  user: "jane"
  groups: ["developers"]
  resourceAttributes:
    namespace: "my-namespace"
    verb: "get"
    resource: "pods"
    group: ""
    version: "v1"
```

## Relationships
- **SubjectAccessReview** — cluster-scoped equivalent for checking permissions across the entire cluster
- **SelfSubjectAccessReview** — allows a user to check their own permissions
- **RBAC (Roles/RoleBindings)** — the authorization backend that typically evaluates these reviews
- **Namespace policies** — LocalSubjectAccessReview is the mechanism for programmatically verifying namespace-scoped RBAC grants

## Exam-Relevant Points
- LocalSubjectAccessReview is **namespace-scoped**; SubjectAccessReview is **cluster-scoped**
- Exactly **one of** `resourceAttributes` or `nonResourceAttributes` must be set in the spec
- The `allowed` field in `.status` is **required**; `denied` is optional
- When `allowed=false` and `denied=false`, the authorizer has **no opinion** (not the same as denied)
- The `verb` field in `resourceAttributes` uses Kubernetes API verbs (`get`, `list`, `watch`, `create`, `update`, `delete`, `proxy`), not HTTP verbs
- The `verb` field in `nonResourceAttributes` uses standard **HTTP verbs**
- Empty string `""` for namespace in LocalSubjectAccessReview defaults to the review's own namespace

