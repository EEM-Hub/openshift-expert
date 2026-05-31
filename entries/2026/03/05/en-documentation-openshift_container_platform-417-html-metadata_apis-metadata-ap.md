---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/metadata-apis
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-metadata-ap.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:15

## Overview
The Metadata APIs chapter in OpenShift Container Platform 4.17 catalogs the core API resources classified under "metadata." These resources handle cluster-internal bookkeeping — tracking API usage, storing configuration data, recording events, managing namespaces, and supporting controller state — rather than representing user workloads directly.

## Key Concepts
- **APIRequestCount** (`apiserver.openshift.io/v1`) — OpenShift-specific resource that tracks requests made to an API. Instance names must follow the pattern `resource.version.group`. Compatibility level 1 (stable within a major release for 12+ months or 3 minor releases).
- **Binding** (`v1`) — Ties one object to another (e.g., scheduler binding a pod to a node). **Deprecated since 1.7** — use the `bindings` subresource of pods instead.
- **ComponentStatus** (`v1`) — Holds cluster validation info. **Deprecated in v1.19+**.
- **ConfigMap** (`v1`) — Holds configuration data for pods to consume. Key building block for application configuration.
- **ControllerRevision** (`apps/v1`) — Immutable snapshot of state data used internally by DaemonSet and StatefulSet controllers for update and rollback. Cannot be updated after creation (Data field is immutable); can only be deleted.
- **Event** (`events.k8s.io/v1` and `v1`) — Reports of events in the cluster denoting state changes. Two API versions exist. Events have limited retention, are best-effort, and should not be relied upon for consistent triggering.
- **Lease** (`coordination.k8s.io/v1`) — Implements a lease concept, used for leader election and node heartbeats.
- **Namespace** (`v1`) — Provides a scope for resource names; use of multiple namespaces is optional.

## Commands and Syntax
No specific commands on this index page. Relevant CLI interactions:
```bash
# List metadata-type resources
oc api-resources --api-group=""           # core/v1 resources (ConfigMap, Namespace, Event, etc.)
oc api-resources --api-group=apps         # ControllerRevision
oc api-resources --api-group=events.k8s.io  # Event (new API)

# Track API request counts (OpenShift-specific)
oc get apirequestcounts
oc get apirequestcount pods.v1   # instance name = resource.version.group
```

## Relationships
- **ConfigMap** ties directly to pod configuration (volumes, environment variables) — closely related to Secrets and workload APIs.
- **ControllerRevision** is used by **DaemonSet** and **StatefulSet** controllers — connects to workload management and rollback strategies.
- **Lease** underpins leader election (used by controllers, scheduler) and node heartbeat mechanisms.
- **Namespace** is foundational to RBAC, network policies, resource quotas, and multi-tenancy.
- **APIRequestCount** connects to API deprecation tracking and audit/observability — helps identify usage of deprecated APIs before upgrades.
- **Event** resources are surfaced by `oc describe` and `oc get events`, connecting to troubleshooting workflows.

## Exam-Relevant Points
- **APIRequestCount instance naming**: must be `resource.version.group` — this is an OpenShift-specific resource, not upstream Kubernetes.
- **Binding is deprecated** — know that pod-to-node binding now uses the bindings subresource.
- **ComponentStatus is deprecated** since v1.19.
- **ControllerRevision is immutable** after creation — the API server rejects mutations to the Data field. Used by DaemonSet and StatefulSet for rollback.
- **Two Event API versions exist**: `v1` (core) and `events.k8s.io/v1` — events are best-effort and have limited retention.
- **ConfigMap** stores non-confidential configuration data (contrast with **Secret** for sensitive data).
- **Namespace** usage is optional but central to multi-tenancy — a frequently tested topic.
- All resources listed here are type `object` — they are standard Kubernetes/OpenShift API objects.

