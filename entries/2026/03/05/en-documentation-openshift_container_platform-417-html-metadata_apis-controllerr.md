---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/controllerrevision-apps-v1
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-controllerr.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:13

## Overview

ControllerRevision (`apps/v1`) is a Kubernetes/OpenShift API resource that stores an immutable snapshot of state data. It is primarily used internally by DaemonSet and StatefulSet controllers to support update and rollback operations. Once created, a ControllerRevision's `data` field cannot be mutated — the API server rejects any such attempts — but the object can be deleted.

## Key Concepts

- **Immutable snapshots**: ControllerRevision captures a point-in-time state; the `data` field cannot be updated after creation
- **Internal use**: Primarily consumed by DaemonSet and StatefulSet controllers, not typically managed directly by users
- **API group**: `apps/v1` — a standard Kubernetes API, not OpenShift-specific
- **Required field**: `revision` (integer) — indicates which revision of state the data represents
- **Data field**: Type `RawExtension` — holds serialized state; clients are responsible for serialization/deserialization
- **Namespaced resource**: ControllerRevisions exist within a namespace
- **Object type**: `object`

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods | Scope |
|----------|---------|-------|
| `/apis/apps/v1/controllerrevisions` | GET (list/watch) | Cluster-wide |
| `/apis/apps/v1/namespaces/{namespace}/controllerrevisions` | GET, POST, DELETE (collection) | Namespaced |
| `/apis/apps/v1/namespaces/{namespace}/controllerrevisions/{name}` | GET, PUT, PATCH, DELETE | Single resource |

**Key query parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate)

**Watch endpoints** (deprecated — use `watch` parameter on list operations instead):
- `/apis/apps/v1/watch/controllerrevisions`
- `/apis/apps/v1/watch/namespaces/{namespace}/controllerrevisions`
- `/apis/apps/v1/watch/namespaces/{namespace}/controllerrevisions/{name}`

## Relationships

- **DaemonSet**: Uses ControllerRevisions to track rollout history and support rollback
- **StatefulSet**: Uses ControllerRevisions for update and rollback of stateful workloads
- **Metadata APIs**: ControllerRevision is categorized under OpenShift's Metadata APIs
- **ObjectMeta**: Standard Kubernetes metadata (labels, annotations, ownerReferences) — ownerReferences typically point back to the controlling DaemonSet or StatefulSet

## Exam-Relevant Points

- ControllerRevision's `data` field is **immutable after creation** — the API server enforces this
- The `revision` field (integer) is the only **required** field
- ControllerRevisions are used by both **DaemonSet and StatefulSet** controllers (not Deployments — those use ReplicaSets for revision tracking)
- The resource is **namespaced**, not cluster-scoped
- The dedicated `/watch/` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `fieldValidation` defaults changed at Kubernetes v1.23: from `Ignore` to `Warn`
- DELETE on the namespaced collection endpoint deletes **all** ControllerRevisions in that namespace

