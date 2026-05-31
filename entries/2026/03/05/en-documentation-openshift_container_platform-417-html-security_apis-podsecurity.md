---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/podsecuritypolicysubjectreview-security-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-podsecurity.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:49

## Overview
PodSecurityPolicySubjectReview is an OpenShift Security API resource (`security.openshift.io/v1`) that checks whether a specific user or service account can create a given PodTemplateSpec. It evaluates the pod spec against applicable SecurityContextConstraints (SCCs) to determine if the workload would be allowed.

## Key Concepts
- **Purpose**: Pre-flight check to determine if a user/SA/group tuple is authorized to create a pod with a specific security profile
- **API Group**: `security.openshift.io/v1` — OpenShift-specific, not upstream Kubernetes
- **Compatibility Level 2**: Stable within a major release for minimum 9 months or 3 minor releases
- **Required field**: `spec` (and within spec, `template` is required)
- **`allowedBy` in status**: References the specific SCC (or PodSecurityPolicy) rule that permits the PodTemplateSpec; `nil` means denied
- **User/group logic**: If `user` is specified without `groups`, it tests as if the user belongs to no groups. If both are empty, only the `serviceAccountName` from the template is evaluated.

## Commands and Syntax

**API Endpoint:**
```
POST /apis/security.openshift.io/v1/namespaces/{namespace}/podsecuritypolicysubjectreviews
```

**Spec fields:**
| Field | Type | Description |
|-------|------|-------------|
| `spec.template` | PodTemplateSpec | The pod spec to evaluate (required) |
| `spec.user` | string | User to test |
| `spec.groups` | array(string) | Groups to test |

**Status fields:**
| Field | Type | Description |
|-------|------|-------------|
| `status.allowedBy` | ObjectReference | The SCC/PSP that allows it; nil = denied |
| `status.reason` | string | Failure reason |
| `status.template` | PodTemplateSpec | Pod spec after defaulting |

**Query parameters:** `dryRun`, `fieldValidation` (Ignore/Warn/Strict)

## Relationships
- **SecurityContextConstraints (SCCs)**: The `allowedBy` field references which SCC permitted the pod — this is the core authorization mechanism being evaluated
- **PodSecurityPolicy (PSP)**: Also referenced as a possible rule source (PSPs are deprecated upstream but the API still references them)
- **ServiceAccounts**: When user/groups are empty, evaluation falls back to the SA specified in the template
- **Related APIs**: `PodSecurityPolicySelfSubjectReview` (checks for the requesting user) and `PodSecurityPolicyReview` (checks across multiple users/SAs)

## Exam-Relevant Points
- This is a **namespace-scoped** resource (endpoint includes `{namespace}`)
- It answers "can this user/SA create this pod?" — useful for troubleshooting SCC-related pod admission failures
- The `status.allowedBy` being nil explicitly means the request was **denied**
- When only `serviceAccountName` is set in the template (no user/groups in spec), evaluation uses only the SA's SCC bindings
- This is an **OpenShift-specific** API, not available in vanilla Kubernetes
- HTTP responses: 200 OK, 201 Created, 202 Accepted all return the review object; 401 returns empty

