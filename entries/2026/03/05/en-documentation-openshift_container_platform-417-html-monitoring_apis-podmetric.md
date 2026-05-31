---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/podmetrics-metrics-k8s-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-podmetric.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:18

## Overview
PodMetrics is a Kubernetes API resource (API group `metrics.k8s.io/v1beta1`) that exposes resource usage metrics for pods in OpenShift. It reports CPU and memory consumption for each container within a pod, collected over a defined time window.

## Key Concepts
- **PodMetrics** sets resource usage metrics of a pod; it is a read-only API object (no create/update/delete endpoints)
- Required fields: `timestamp`, `window`, `containers`
- **ContainerMetrics** (nested object) requires `name` and `usage`; the `name` corresponds to `pod.spec.containers[].name`
- Memory usage reported is the **memory working set** (not RSS or total allocated)
- All container metrics within a pod are collected within the **same time window** (`[Timestamp - Window, Timestamp]`)
- The `usage` field is of type `Quantity` (standard Kubernetes resource quantity format, e.g., `100m` for CPU, `64Mi` for memory)

## Commands and Syntax

**API Endpoints (all GET-only):**

| Endpoint | Purpose |
|----------|---------|
| `/apis/metrics.k8s.io/v1beta1/pods` | List PodMetrics across all namespaces |
| `/apis/metrics.k8s.io/v1beta1/namespaces/{namespace}/pods` | List PodMetrics in a specific namespace |
| `/apis/metrics.k8s.io/v1beta1/namespaces/{namespace}/pods/{name}` | Get PodMetrics for a specific pod |

**CLI equivalents:**
```bash
# Get metrics for all pods in current namespace
oc top pods

# Get metrics for a specific pod
oc top pod <pod-name>

# Raw API call
oc get --raw /apis/metrics.k8s.io/v1beta1/namespaces/myns/pods
```

## Relationships
- **Metrics Server**: PodMetrics are served by the metrics-server (or OpenShift's monitoring stack); without it, these endpoints return nothing
- **HorizontalPodAutoscaler (HPA)**: HPA consumes PodMetrics to make scaling decisions based on CPU/memory utilization
- **NodeMetrics**: Sibling resource that provides node-level resource usage
- **`oc top`/`kubectl top`**: CLI commands that consume this API
- **Resource requests/limits**: PodMetrics usage values are compared against container resource requests/limits for utilization calculations

## Exam-Relevant Points
- PodMetrics is **read-only** — only GET operations are available (no POST, PUT, DELETE)
- The API group is `metrics.k8s.io/v1beta1` (not part of core API)
- Memory usage specifically means the **memory working set**
- The `timestamp` and `window` fields together define the collection interval: `[Timestamp - Window, Timestamp]`
- Container names in PodMetrics map directly to `pod.spec.containers[].name`
- This API underpins `oc top pods` and HPA functionality

