---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/autoscale_apis/scale-autoscaling-v1
source: sources/en-documentation-openshift_container_platform-417-html-autoscale_apis-scale-auto.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:29



## Overview

The Scale resource (`autoscaling/v1`) represents a scaling request for a resource in OpenShift Container Platform. It is a subresource that provides a uniform interface to read and update the replica count of Deployments, ReplicaSets, StatefulSets, and ReplicationControllers via the Kubernetes API.

## Key Concepts

- **Scale** is a subresource (not a standalone resource) — it's accessed as a child endpoint of scalable resources
- The Scale object has two key sections:
  - **spec.replicas** (integer): the *desired* number of instances
  - **status.replicas** (integer, required): the *actual/observed* number of instances
- **status.selector**: a label selector string matching pods that count toward the replica total
- API group: `autoscaling/v1`
- The Scale subresource is the mechanism that HorizontalPodAutoscalers use to adjust replica counts

## Commands and Syntax

**API Endpoints** — each supports GET, PATCH, and PUT:

| Resource | Endpoint |
|---|---|
| Deployment | `/apis/apps/v1/namespaces/{namespace}/deployments/{name}/scale` |
| ReplicaSet | `/apis/apps/v1/namespaces/{namespace}/replicasets/{name}/scale` |
| StatefulSet | `/apis/apps/v1/namespaces/{namespace}/statefulsets/{name}/scale` |
| ReplicationController | `/api/v1/namespaces/{namespace}/replicationcontrollers/{name}/scale` |

**HTTP Methods:**
- **GET** — read current scale (returns 200 or 401)
- **PATCH** — partially update scale (returns 200/201 or 401)
- **PUT** — replace scale entirely (returns 200/201 or 401)

**Common Parameters for PATCH/PUT:**
- `dryRun`: set to `All` to validate without persisting
- `fieldValidation`: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (fail on unknown/duplicate fields)

**CLI equivalent:**
```bash
oc scale deployment/<name> --replicas=<count>
```

## Relationships

- **HorizontalPodAutoscaler (HPA)** uses the Scale subresource to adjust replicas automatically based on metrics
- Applies to workload resources: **Deployments**, **ReplicaSets**, **StatefulSets**, and **ReplicationControllers**
- The **status.selector** field ties back to **label selectors** on pods
- Note: ReplicationControllers use the core API (`/api/v1/`) while the others use the apps API (`/apis/apps/v1/`)

## Exam-Relevant Points

- The Scale subresource is part of `autoscaling/v1`, not `apps/v1`
- **spec.replicas** = desired count; **status.replicas** = actual observed count — know the difference
- Four resource types support the Scale subresource: Deployment, ReplicaSet, StatefulSet, ReplicationController
- `fieldValidation` defaults changed at Kubernetes v1.23: `Ignore` → `Warn`
- The `dryRun=All` parameter lets you validate scale changes without applying them
- Scale is a *subresource*, accessed via `/{resource-name}/scale` — not a top-level API object

