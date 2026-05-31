---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/authorization_apis/selfsubjectrulesreview-authorization-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-authorization_apis-selfsu.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:26

## Overview

SelfSubjectRulesReview is a Kubernetes authorization API resource (`authorization.k8s.io/v1`) that enumerates the set of actions the current user can perform within a specific namespace. It is designed for UI purposes (show/hide actions) and quick permission reasoning, but explicitly should **not** be used by external systems for authorization decisions.

## Key Concepts

- **Purpose**: Lets the current user discover what actions they are allowed to perform in a given namespace
- **Results may be incomplete**: The returned list depends on the server's authorization mode and any errors during evaluation
- **Additive rules model**: If a rule appears in the results, the subject definitely has that permission, even if the list is incomplete
- **Not for authorization decisions**: External systems should use `SubjectAccessReview` or `LocalAccessReview` instead — using SelfSubjectRulesReview raises confused deputy, caching, and correctness concerns
- **Two rule categories in status**:
  - `resourceRules` — actions allowed on Kubernetes resources (verbs: get, list, watch, create, update, delete, proxy)
  - `nonResourceRules` — actions allowed on non-resource URLs (verbs: get, post, put, delete, patch, head, options)
- **`incomplete` flag**: Boolean in status indicating whether the results are partial (e.g., when an external authorizer doesn't support rules evaluation)
- **`evaluationError`**: String field reporting errors during rule evaluation

## Commands and Syntax

**API Endpoint:**
```
POST /apis/authorization.k8s.io/v1/selfsubjectrulesreviews
```

**Spec** (required field):
```yaml
spec:
  namespace: "my-namespace"   # Required — namespace to evaluate rules for
```

**Status response structure:**
```yaml
status:
  incomplete: false
  evaluationError: ""
  resourceRules:
    - apiGroups: [""]
      resources: ["pods"]
      resourceNames: []
      verbs: ["get", "list", "watch"]
  nonResourceRules:
    - nonResourceURLs: ["/healthz"]
      verbs: ["get"]
```

**Query parameters:** `dryRun`, `fieldValidation` (Ignore/Warn/Strict)

**HTTP responses:** 200 OK, 201 Created, 202 Accepted, 401 Unauthorized

## Relationships

- **SubjectAccessReview / LocalSubjectAccessReview**: The correct alternatives for programmatic authorization decisions (SelfSubjectRulesReview is only for UI/informational use)
- **RBAC**: The rules returned reflect the cumulative effect of Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings
- **Namespace-scoped**: Requires a namespace in the spec; evaluates permissions within that namespace context
- **Wildcard `*`**: Used across apiGroups, resources, resourceNames, verbs, and nonResourceURLs to mean "all"

## Exam-Relevant Points

- SelfSubjectRulesReview is for **UI display purposes only**, not for driving authorization decisions
- The correct APIs for authorization decisions are **SubjectAccessReview** and **LocalSubjectAccessReview**
- Results can be **incomplete** — the `incomplete` boolean and `evaluationError` string indicate this
- Authorization rules are **additive** — presence in the list confirms permission even if the list is incomplete
- The spec requires a **namespace** field
- The API group is `authorization.k8s.io/v1`
- Only supports **POST** (create) — no GET/LIST/DELETE operations
- `resourceRules` cover API resources; `nonResourceRules` cover URL paths like `/healthz`

