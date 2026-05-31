---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/event-events-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-event-event.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:13



## Overview
The Event resource (`events.k8s.io/v1`) in OpenShift/Kubernetes is a report of a state change or notable occurrence within the cluster. Events are informational, best-effort, supplemental data with limited retention time. They are namespaced resources used for observability and troubleshooting, not for reliable state tracking.

## Key Concepts
- **Events are informative, not authoritative** — consumers should not rely on event timing, reasons, or continued existence for decision-making
- **Limited retention** — events are automatically cleaned up; they are ephemeral by design
- **Required field**: `eventTime` (MicroTime) — when the event was first observed
- **Event types**: `Normal` and `Warning` (new types may be added in the future)
- **`regarding`** — the primary object the event is about (e.g., a Pod, ReplicaSet)
- **`related`** — optional secondary object for complex actions (e.g., object created as a result of the regarding object)
- **`reportingController`** — the controller that emitted the event (e.g., `kubernetes.io/kubelet`)
- **`reportingInstance`** — specific controller instance ID (e.g., `kubelet-xyzf`)
- **`series`** — tracks repeated/continuous events with a `count` and `lastObservedTime`; both fields are required within the series object
- **`note`** — human-readable description, max 1kB recommended but libraries should handle up to 64kB
- **`reason`** and **`action`** — both max 128 characters; `reason` is human-readable, `action` is machine-readable
- **Deprecated fields** exist for backward compatibility with `core/v1` Event type: `deprecatedCount`, `deprecatedFirstTimestamp`, `deprecatedLastTimestamp`, `deprecatedSource`

## Commands and Syntax
**API Group**: `events.k8s.io/v1`

**Key API Endpoints**:
```
# List/watch all events cluster-wide
GET /apis/events.k8s.io/v1/events

# Namespaced operations
GET    /apis/events.k8s.io/v1/namespaces/{namespace}/events      # list
POST   /apis/events.k8s.io/v1/namespaces/{namespace}/events      # create
DELETE /apis/events.k8s.io/v1/namespaces/{namespace}/events      # delete collection

# Single event operations
GET    /apis/events.k8s.io/v1/namespaces/{namespace}/events/{name}
PUT    /apis/events.k8s.io/v1/namespaces/{namespace}/events/{name}
PATCH  /apis/events.k8s.io/v1/namespaces/{namespace}/events/{name}
DELETE /apis/events.k8s.io/v1/namespaces/{namespace}/events/{name}
```

**Common CLI usage**:
```bash
oc get events -n <namespace>
oc get events --sort-by='.lastTimestamp'
```

**Query parameters**:
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`
- Dedicated `/watch/` endpoints are deprecated — use the `watch` parameter on list operations instead

## Relationships
- **ObjectReference** (`regarding`, `related`) links events to other Kubernetes resources (Pods, Deployments, ReplicaSets, etc.)
- **Metadata APIs** — Event is part of the Metadata API group alongside other metadata resources
- **Controllers** — events are emitted by controllers (kubelet, scheduler, deployment-controller, etc.) to report on resource lifecycle
- **`oc describe`** — events are shown at the bottom of `oc describe` output for resources, making them key for troubleshooting
- **EventSeries** — aggregates repeated events to reduce API server load

## Exam-Relevant Points
- Events use API group `events.k8s.io/v1` (not `v1` core Events, which are the older version)
- `eventTime` is the only required field (besides standard metadata)
- Events are **namespaced** resources
- Event `type` values are `Normal` and `Warning`
- Events have **limited retention** and should not be relied upon for persistent state
- The `/watch/` endpoints are **deprecated** — prefer using the `watch` query parameter on list operations
- `fieldValidation` default changed to `Warn` in Kubernetes v1.23+
- Events are best-effort supplemental data — not a reliable audit trail

