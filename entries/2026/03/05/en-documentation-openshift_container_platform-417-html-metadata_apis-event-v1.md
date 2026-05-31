---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/event-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-event-v1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:14



## Overview

The Event API (`v1`) in OpenShift Container Platform provides a mechanism for reporting occurrences within the cluster. Events are informational, best-effort, supplemental data with limited retention. They should not be relied upon for consistent timing or permanent existence — they are transient records of what happened to cluster objects.

## Key Concepts

- **Event** is a core `v1` API object (not OpenShift-specific; inherited from Kubernetes)
- Events have **limited retention time** — they are automatically garbage-collected
- Event triggers and messages **may evolve over time**; consumers should not depend on stable `reason` values mapping to consistent triggers
- Required fields: `metadata` and `involvedObject`
- **Type** field has two standard values: `Normal` and `Warning` (new types may be added)
- **involvedObject** is an `ObjectReference` that identifies what the event is about (pod, node, deployment, etc.)
- **series** tracks recurring events with a count and `lastObservedTime`
- **source** identifies the component and host that generated the event
- **reportingComponent** names the controller (e.g., `kubernetes.io/kubelet`)
- **count** tracks how many times an identical event has occurred (event deduplication)
- **firstTimestamp** / **lastTimestamp** bracket the window of occurrences
- **related** is an optional secondary `ObjectReference` for associated objects

## Commands and Syntax

### API Endpoints

| Endpoint | Methods | Scope |
|----------|---------|-------|
| `/api/v1/events` | GET (list/watch) | Cluster-wide |
| `/api/v1/namespaces/{namespace}/events` | GET, POST, DELETE (collection) | Namespaced |
| `/api/v1/namespaces/{namespace}/events/{name}` | GET, PUT, PATCH, DELETE | Single event |

### CLI equivalents (common usage)

```bash
# List events in current namespace
oc get events

# List events cluster-wide
oc get events -A

# Watch events in real time
oc get events -w

# Filter events for a specific resource
oc get events --field-selector involvedObject.name=<pod-name>
```

### fieldValidation parameter values (POST/PUT/PATCH)
- **Ignore** — silently drops unknown fields (default pre-v1.23)
- **Warn** — returns warnings for unknown/duplicate fields (default v1.23+)
- **Strict** — rejects request if unknown/duplicate fields are present

## Relationships

- **Metadata APIs** — Event is part of the Metadata API group alongside ConfigMap, Namespace, etc.
- **ObjectReference** — Events link to any cluster object (Pods, Nodes, Deployments, etc.) via `involvedObject`
- **Watch mechanism** — Dedicated `/watch/` endpoints exist but are deprecated in favor of the `?watch=true` parameter on list endpoints
- **Kubernetes core API** — Events are `v1` core resources (not events.k8s.io/v1 which is the newer API)
- **Controllers/Kubelet** — Events are emitted by controllers, the kubelet, scheduler, and other components identified via `source` and `reportingComponent`

## Exam-Relevant Points

- Events are **namespaced resources** but can be listed cluster-wide via `/api/v1/events`
- Events are **informational only** with limited retention — do not use them as a reliable audit log
- The two standard event types are **Normal** and **Warning**
- The `involvedObject` field is **required** and uses an `ObjectReference` structure
- The `/watch/` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `dryRun` parameter accepts value `All` to process all dry run stages without persisting changes
- Know how to filter events by involved object using field selectors

