---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/rangeallocation-security-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-rangealloca.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:49



## Overview

RangeAllocation is an OpenShift-specific Security API resource (`security.openshift.io/v1`) that tracks the allocation of UID ranges for security groups. It uses a bitmap to represent which ranges in a given UID span are taken, enabling OpenShift to manage unique UID range assignments across namespaces and projects. It is a **Compatibility Level 4** API, meaning no stability guarantees are provided.

## Key Concepts

- **RangeAllocation** tracks which UID ranges have been assigned, using a bitmap serialized as the `data` field
- **Required fields**: `range` (string label like `"1000000000-2000000000/10000"`) and `data` (bitmap of allocated ranges)
- **Compatibility Level 4**: No compatibility guarantees — the API can change at any point for any reason; not suitable for applications needing long-term support
- The `data` field is a byte array bitmap where each bit set to 1 means that range is taken
- The `range` field format is `"start-end/blockSize"`, defining the UID range space and allocation block size
- This is a cluster-scoped resource (no namespace in the API path)

## Commands and Syntax

**API Endpoints:**
```
# List/create/delete collection
GET/POST/DELETE /apis/security.openshift.io/v1/rangeallocations

# Single resource CRUD
GET/PUT/PATCH/DELETE /apis/security.openshift.io/v1/rangeallocations/{name}

# Watch (deprecated — use 'watch' parameter instead)
GET /apis/security.openshift.io/v1/watch/rangeallocations
GET /apis/security.openshift.io/v1/watch/rangeallocations/{name}
```

**Common parameters:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`

## Relationships

- Part of the **Security APIs** group (`security.openshift.io/v1`), alongside SecurityContextConstraints (SCCs)
- Directly related to **UID range management** for projects/namespaces — OpenShift assigns each namespace a unique UID range, and RangeAllocation tracks which ranges are in use
- Connected to **SCC** enforcement, which controls the UID ranges pods can use
- Related to OpenShift's **multi-tenant security model** where each namespace gets isolated UID ranges

## Exam-Relevant Points

- RangeAllocation is a **Compatibility Level 4** API — no stability guarantees
- It is a **cluster-scoped** resource (not namespaced)
- The `range` and `data` fields are both **required**
- The `range` field uses the format `"start-end/blockSize"` (e.g., `"1000000000-2000000000/10000"`)
- Watch endpoints are **deprecated** — use the `watch` parameter with list operations instead
- The `fieldValidation` parameter defaults to `Warn` in Kubernetes v1.23+, which sends warnings for unknown/duplicate fields
- This is an internal-use API for OpenShift's UID range allocation system, not typically manipulated directly by administrators

