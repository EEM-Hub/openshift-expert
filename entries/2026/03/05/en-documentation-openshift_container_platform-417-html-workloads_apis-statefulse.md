---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/statefulset-apps-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-statefulse.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:33



## Overview

The StatefulSet resource (`apps/v1`) manages a set of pods with **consistent, stable identities** for both networking (stable DNS/hostname) and storage (persistent volume claims). It guarantees that a given network identity always maps to the same storage identity, making it essential for stateful applications like databases and distributed systems in OpenShift 4.17.

## Key Concepts

- **Stable Identity Guarantees**: Each pod gets a consistent network identity (DNS/hostname) and storage identity (PVC), and these mappings are preserved across rescheduling.
- **Pod Naming Convention**: Pods are named `<statefulsetname>-<podindex>` (e.g., `web-0`, `web-1`, `web-2`).
- **DNS Pattern**: Pods get DNS names following `pod-specific-string.serviceName.default.svc.cluster.local`.
- **Required Spec Fields**: `selector`, `template`, and `serviceName` are mandatory.
- **serviceName**: Must reference a **pre-existing** headless Service responsible for the network identity of the set.
- **Pod Management Policies**:
  - `OrderedReady` (default): Pods created sequentially (0, 1, 2…), waiting for each to be ready; scaled down in reverse order.
  - `Parallel`: All pods created/deleted simultaneously without waiting.
- **Update Strategies**:
  - `RollingUpdate` (default): Updates applied respecting ordering constraints.
  - `OnDelete`: Legacy behavior; pods only updated when manually deleted.
- **RollingUpdate Partition**: Setting `partition` to an ordinal value enables **canary deployments** — only pods with ordinal >= partition are updated.
- **maxUnavailable** (alpha): Controls how many pods can be unavailable during a rolling update.
- **PVC Retention Policy**: `whenDeleted` and `whenScaled` control PVC lifecycle:
  - `Retain` (default): PVCs are kept when StatefulSet is deleted or scaled down.
  - `Delete`: PVCs are removed on deletion or scale-down.
- **Ordinals**: `.spec.ordinals.start` allows starting pod indices from a number other than 0 (e.g., 1-indexed).
- **volumeClaimTemplates**: Defines PVC templates; each claim must have a matching `volumeMount` by name in the pod template.
- **restartPolicy**: Only `Always` is allowed in the pod template.
- **minReadySeconds**: Time a pod must be ready without crashes before considered available (default: 0).
- **revisionHistoryLimit**: Max revisions maintained (default: 10).

## Commands and Syntax

**API Group**: `apps/v1`

**Key API Endpoints**:
```
GET    /apis/apps/v1/statefulsets                                    # List all (cluster-wide)
POST   /apis/apps/v1/namespaces/{namespace}/statefulsets             # Create
GET    /apis/apps/v1/namespaces/{namespace}/statefulsets             # List in namespace
GET    /apis/apps/v1/namespaces/{namespace}/statefulsets/{name}      # Read specific
PUT    /apis/apps/v1/namespaces/{namespace}/statefulsets/{name}      # Replace
PATCH  /apis/apps/v1/namespaces/{namespace}/statefulsets/{name}      # Partial update
DELETE /apis/apps/v1/namespaces/{namespace}/statefulsets/{name}      # Delete
GET    /apis/apps/v1/namespaces/{namespace}/statefulsets/{name}/status  # Read status
```

**Status Fields**: `replicas`, `readyReplicas`, `availableReplicas`, `currentReplicas`, `updatedReplicas`, `currentRevision`, `updateRevision`, `observedGeneration`, `conditions`.

## Relationships

- **Headless Service**: A StatefulSet requires a pre-existing headless Service (`serviceName`) to provide network identity.
- **PersistentVolumeClaims**: Created from `volumeClaimTemplates`; PVCs outlive pods by default (Retain policy).
- **PodTemplateSpec**: Shared concept with Deployments/ReplicaSets but with unique identity semantics.
- **ControllerRevision**: Used internally for revision history tracking (`revisionHistoryLimit`).
- **Contrast with Deployments**: Deployments treat pods as interchangeable; StatefulSets give each pod a unique, stable identity.

## Exam-Relevant Points

- StatefulSets guarantee **stable network identity maps to stable storage identity**.
- The `serviceName` field is **required** and the Service **must exist before** the StatefulSet.
- Default pod management is **OrderedReady** (sequential creation, reverse deletion).
- Default update strategy is **RollingUpdate**; `OnDelete` requires manual pod deletion to trigger updates.
- **Partition** in rolling updates enables canary deployments by only updating pods >= partition ordinal.
- PVC retention default is **Retain** — PVCs are NOT deleted when StatefulSet is deleted or scaled down.
- Pod naming is deterministic: `<statefulset-name>-<index>`.
- The only allowed `restartPolicy` in a StatefulSet pod template is **Always**.
- `replicas` defaults to **1** if unspecified.

