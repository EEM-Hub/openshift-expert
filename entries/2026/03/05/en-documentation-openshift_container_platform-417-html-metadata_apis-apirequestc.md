---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/apirequestcount-apiserver-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-apirequestc.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:12



## Overview

The `APIRequestCount` resource (`apiserver.openshift.io/v1`) is an OpenShift-specific API object that tracks requests made to individual API resources. Each instance is named using the format `resource.version.group` and provides detailed request counting broken down by hour, node, user, and HTTP verb. It is a Compatibility Level 1 resource (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **Purpose**: Monitors and audits API usage across the cluster, useful for identifying deprecated API usage and tracking which users/agents are calling specific APIs.
- **Instance naming**: Must follow the pattern `resource.version.group` (e.g., `pods.v1.`, `deployments.v1.apps`).
- **Request tracking hierarchy**: Requests are organized as: hour → node → user → verb, providing granular visibility.
- **`removedInRelease`**: A status field indicating in which OpenShift release the tracked API will be removed — critical for deprecated API migration planning.
- **`numberOfUsersToReport`** (spec): Controls how many top users are included in the report (default: 10).
- **`currentHour`**: A convenience field showing the current hour's request data, reset every hour.
- **`last24h`**: An array indexed 0–23 by hour of day (index 0 = 12:00AM–12:59AM, index 6 = 6:00AM–6:59AM, etc.).
- **`requestCount`**: Aggregated sum across all hours, nodes, and users at the top status level.
- **User tracking includes `userAgent`**: Distinguishes different binaries (containers) even for the same user identity.
- **Best-effort accuracy**: After apiserver restarts, the top-user list may be imprecise.

## Commands and Syntax

```bash
# List all API request counts
oc get apirequestcounts

# View a specific API's request count (e.g., for deployments.v1.apps)
oc get apirequestcount deployments.v1.apps -o yaml

# Find deprecated APIs still in use (removedInRelease is set)
oc get apirequestcounts -o jsonpath='{range .items[?(@.status.removedInRelease!="")]}{.metadata.name}{"\t"}{.status.removedInRelease}{"\t"}{.status.requestCount}{"\n"}{end}'
```

**API Endpoints:**
| Endpoint | Methods |
|---|---|
| `/apis/apiserver.openshift.io/v1/apirequestcounts` | GET (list), POST (create), DELETE (collection) |
| `/apis/apiserver.openshift.io/v1/apirequestcounts/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/apiserver.openshift.io/v1/apirequestcounts/{name}/status` | GET, PUT, PATCH |

## Relationships

- **API Deprecation & Migration**: `removedInRelease` directly ties to OpenShift upgrade readiness — administrators must check APIRequestCounts before upgrading to identify deprecated API usage.
- **Cluster Upgrades**: The OpenShift upgrade process may block or warn if deprecated APIs tracked by APIRequestCount are still in active use.
- **RBAC / Audit Logging**: Complements Kubernetes audit logging by providing aggregated per-user, per-verb counts rather than individual audit events.
- **Node Architecture**: The `byNode` breakdown reflects the multi-master API server topology.

## Exam-Relevant Points

- The instance name format is `resource.version.group` — this naming convention is important to remember.
- `removedInRelease` identifies APIs that will be removed in a future release — key for upgrade preparation.
- Default `numberOfUsersToReport` is **10**.
- `last24h` is indexed by hour of day (0–23), not a rolling window of individual hours.
- `currentHour` resets on the hour boundary.
- This is an OpenShift-specific resource (`apiserver.openshift.io/v1`), not part of upstream Kubernetes.
- Primary use case: identifying deprecated API usage before cluster upgrades.
- Compatibility Level 1 = stable for minimum 12 months or 3 minor releases.

