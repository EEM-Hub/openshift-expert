---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/daemonset-apps-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-daemonset-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:30

## Overview
This page documents the DaemonSet resource (`apps/v1` API group) in OpenShift Container Platform 4.17. A DaemonSet ensures that a copy of a specific pod runs on every node (or a subset of nodes matching a node selector) in the cluster. The page covers the full API specification including spec, status, update strategies, and all REST API endpoints.

## Key Concepts
- **DaemonSet** ensures exactly one copy of a pod runs on every matching node (or all nodes if no node selector is specified)
- **Required spec fields**: `selector` (label query over managed pods) and `template` (pod template); selector must match template labels
- **restartPolicy**: The only allowed value in a DaemonSet pod template is `"Always"`
- **minReadySeconds**: Seconds a new pod must be ready without crashing before considered available (default: 0)
- **revisionHistoryLimit**: Number of old revisions retained for rollback (default: 10)
- **Update strategies**: `RollingUpdate` (default) replaces pods one node at a time; `OnDelete` replaces only when manually killed
- **RollingUpdate parameters**:
  - `maxSurge`: Max nodes that can have both old and new pod simultaneously (default: 0); accepts absolute number or percentage
  - `maxUnavailable`: Max pods that can be unavailable during update (default: 1); accepts absolute number or percentage
  - `maxSurge` and `maxUnavailable` cannot both be 0
- **Status required fields**: `currentNumberScheduled`, `numberMisscheduled`, `desiredNumberScheduled`, `numberReady`
- **collisionCount**: Used by the controller as a collision avoidance mechanism for ControllerRevision naming

## Commands and Syntax
**API Endpoints:**
- `GET /apis/apps/v1/daemonsets` — list all DaemonSets cluster-wide
- `GET /apis/apps/v1/namespaces/{namespace}/daemonsets` — list DaemonSets in a namespace
- `POST /apis/apps/v1/namespaces/{namespace}/daemonsets` — create a DaemonSet
- `GET /apis/apps/v1/namespaces/{namespace}/daemonsets/{name}` — read a specific DaemonSet
- `PUT /apis/apps/v1/namespaces/{namespace}/daemonsets/{name}` — replace a DaemonSet
- `PATCH /apis/apps/v1/namespaces/{namespace}/daemonsets/{name}` — partially update a DaemonSet
- `DELETE /apis/apps/v1/namespaces/{namespace}/daemonsets/{name}` — delete a DaemonSet
- `DELETE /apis/apps/v1/namespaces/{namespace}/daemonsets` — delete collection of DaemonSets
- `GET/PUT/PATCH .../daemonsets/{name}/status` — read or update status subresource

**Common parameters**: `dryRun` (set to `"All"` for dry-run), `fieldValidation` (`Ignore`, `Warn` [default v1.23+], `Strict`)

## Relationships
- **Pods**: DaemonSets create and manage pods via pod templates, similar to Deployments and ReplicaSets
- **Nodes**: DaemonSets are node-centric — they schedule one pod per qualifying node, unlike Deployments which are replica-count-centric
- **Label Selectors**: Uses the same `LabelSelector` mechanism as other workload controllers
- **ControllerRevision**: Used internally to track revision history for rollbacks (referenced via `collisionCount`)
- **Update Strategies**: Shares the RollingUpdate concept with Deployments but with node-specific semantics (`maxSurge`/`maxUnavailable` are per-node counts rather than replica counts)

## Exam-Relevant Points
- DaemonSets belong to the `apps/v1` API group — not `extensions` (which is deprecated)
- The **only allowed restartPolicy** for DaemonSet pod templates is `"Always"`
- Both `selector` and `template` are **required** fields in the spec, and selector must match template labels
- Default update strategy is **RollingUpdate** (not OnDelete)
- `maxSurge` defaults to **0**, `maxUnavailable` defaults to **1** — they cannot both be 0
- `revisionHistoryLimit` defaults to **10**
- Status fields distinguish between `currentNumberScheduled` (nodes running the pod that should be), `numberMisscheduled` (nodes running it that shouldn't be), and `desiredNumberScheduled` (total nodes that should run it)
- DaemonSet is **namespaced** (API paths include `{namespace}`) but can be listed cluster-wide via `/apis/apps/v1/daemonsets`
- The `/watch/` endpoints are **deprecated** — use the `watch` query parameter on list operations instead

