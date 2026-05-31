---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis/flowschema-flowcontrol-apiserver-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis-f.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:42



## Overview

FlowSchema is a Kubernetes API resource (`flowcontrol.apiserver.k8s.io/v1`) used in OpenShift 4.17 for API Priority and Fairness (APF). It defines how inbound API requests are classified into "flows" based on request attributes (subject, verb, resource), and associates those flows with a PriorityLevelConfiguration to control API server request throttling and queuing.

## Key Concepts

- A **flow** is identified by a pair of strings: the FlowSchema name and a "flow distinguisher"
- **FlowSchema** matches requests using rules that test the requesting subject AND the resource/verb being accessed
- **`priorityLevelConfiguration`** (required) — references the PriorityLevelConfiguration that governs how matched requests are handled
- **`matchingPrecedence`** — integer in range [1, 10000] (default: 1000); lower numeric value = higher logical priority; used to break ties when multiple FlowSchemas match a request
- **`distinguisherMethod.type`** — either `"ByUser"` or `"ByNamespace"`, determines how flows within this schema are separated
- **Subjects** can be matched by: `User`, `Group`, or `ServiceAccount` (with required `namespace` + `name`)
- Including both `system:authenticated` and `system:unauthenticated` groups matches **every request**
- **`resourceRules`** match resource requests by verbs, apiGroups, resources, namespaces, and clusterScope
- **`nonResourceRules`** match non-resource URLs (e.g., `/healthz`) by verbs and URL patterns
- At least one of `resourceRules` or `nonResourceRules` must be non-empty in a rule
- `"*"` is a valid wildcard for verbs, apiGroups, resources, user groups, and service account names — when present it must be the only entry

## Commands and Syntax

**API Group/Version:** `flowcontrol.apiserver.k8s.io/v1`

**API Endpoints:**
| Endpoint | Verbs |
|----------|-------|
| `/apis/flowcontrol.apiserver.k8s.io/v1/flowschemas` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/flowcontrol.apiserver.k8s.io/v1/flowschemas/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/flowcontrol.apiserver.k8s.io/v1/flowschemas/{name}/status` | GET, PUT, PATCH |

**Key query parameters:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`

**Watch endpoints** exist but are deprecated in favor of using the `watch` parameter on list operations.

## Relationships

- **PriorityLevelConfiguration** — every FlowSchema must reference one; this controls the actual queuing/concurrency limits
- **API Priority and Fairness (APF)** — FlowSchema is one half of the APF system (the classification half); PriorityLevelConfiguration is the other (the enforcement half)
- **Schedule and Quota APIs** — FlowSchema is categorized under this API group in OpenShift documentation
- **RBAC** — FlowSchema rules reference subjects (users, groups, service accounts) similar to RBAC bindings, but for flow control rather than authorization

## Exam-Relevant Points

- FlowSchema belongs to API group `flowcontrol.apiserver.k8s.io/v1`
- `priorityLevelConfiguration` is the only required field in `.spec`
- `matchingPrecedence` defaults to 1000; lower value = matched first
- Distinguisher types are exactly two: `ByUser` and `ByNamespace`
- A rule matches only if **both** a subject matches **and** a resource/non-resource rule matches
- ServiceAccount subjects require both `name` and `namespace`
- Wildcard `"*"` must be the sole entry when used in verbs, apiGroups, resources, or names
- `clusterScope: true` is needed to match requests that don't specify a namespace
- FlowSchema is a cluster-scoped resource (no namespace in API path)

