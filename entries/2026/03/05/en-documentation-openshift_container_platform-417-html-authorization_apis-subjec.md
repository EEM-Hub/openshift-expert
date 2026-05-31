---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/subjectaccessreview-authorization-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-subjec.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:26

## Overview
SubjectAccessReview is a Kubernetes authorization API resource (`authorization.k8s.io/v1`) used in OpenShift to programmatically check whether a specific user or group can perform a given action. It enables imperative authorization queries against the cluster's authorization layer (typically RBAC).

## Key Concepts
- **SubjectAccessReview** checks if a user/group is authorized to perform an action — returns allowed/denied status
- The `spec` field is required and must contain exactly one of `resourceAttributes` or `nonResourceAttributes`
- **ResourceAttributes**: checks access to Kubernetes resources (pods, services, etc.) with fields for group, name, namespace, resource, subresource, verb, and version
- **NonResourceAttributes**: checks access to non-resource URL paths (e.g., `/healthz`) using HTTP verbs
- The `user` field specifies the subject to test; if `groups` is omitted, the check treats the user as having no group memberships
- `extra` maps to authenticator-provided extra info (passed through to the authorizer)
- **Status fields**: `allowed` (required boolean), `denied` (optional boolean), `reason` (human-readable explanation), `evaluationError` (error during check that may not be fatal)
- If both `allowed` and `denied` are false, the authorizer has no opinion (neither permits nor denies)
- Wildcard `"*"` can be used for group, resource, verb, and version to mean "all"

## Commands and Syntax

**API Endpoint:**
```
POST /apis/authorization.k8s.io/v1/subjectaccessreviews
```

**Example: Check if user "jane" can get pods in namespace "dev":**
```yaml
apiVersion: authorization.k8s.io/v1
kind: SubjectAccessReview
spec:
  user: "jane"
  resourceAttributes:
    namespace: "dev"
    verb: "get"
    resource: "pods"
```

**Using `oc` CLI:**
```bash
oc auth can-i get pods --as=jane -n dev
```

**Query parameters:** `dryRun` (skip persistence), `fieldValidation` (Ignore/Warn/Strict for unknown fields)

**HTTP responses:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

## Relationships
- **SelfSubjectAccessReview**: similar but checks the calling user's own permissions (no `user`/`groups` fields)
- **LocalSubjectAccessReview**: namespace-scoped variant (defaults empty namespace to the target namespace)
- **RBAC (Roles, ClusterRoles, RoleBindings, ClusterRoleBindings)**: the authorization backend that SubjectAccessReview queries against
- **Authentication/User Info**: the `user`, `groups`, `uid`, and `extra` fields mirror what the authenticator provides
- **`oc auth can-i`**: CLI wrapper around SubjectAccessReview and SelfSubjectAccessReview

## Exam-Relevant Points
- SubjectAccessReview is **cluster-scoped** (not namespaced) — there is a single endpoint, not per-namespace
- Exactly **one of** `resourceAttributes` or `nonResourceAttributes` must be set in the spec
- The `allowed` field in `.status` is **required**; `denied`, `reason`, and `evaluationError` are optional
- Empty string for `namespace` in resourceAttributes means **"all namespaces"** for namespace-scoped resources in SubjectAccessReview
- Resource verbs are Kubernetes verbs (`get`, `list`, `watch`, `create`, `update`, `delete`, `proxy`), not HTTP verbs — HTTP verbs are used only for nonResourceAttributes
- The `oc auth can-i --as=<user>` command is the practical CLI equivalent of creating a SubjectAccessReview

