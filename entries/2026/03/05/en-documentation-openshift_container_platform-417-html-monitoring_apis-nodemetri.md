---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/nodemetrics-metrics-k8s-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-nodemetri.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:18

## Overview
NodeMetrics is a Kubernetes Metrics API resource (`metrics.k8s.io/v1beta1`) that exposes resource usage metrics (CPU and memory) for individual nodes in an OpenShift cluster. It is a read-only API used by components like `kubectl top node` and the Horizontal Pod Autoscaler.

## Key Concepts
- **NodeMetrics** reports resource usage (CPU and memory) for a specific node
- Part of the **Metrics API** (`metrics.k8s.io/v1beta1`), not the core Kubernetes API
- Required fields: `timestamp`, `window`, `usage`
- **timestamp** and **window** together define the collection interval: metrics were collected during `[Timestamp - Window, Timestamp]`
- **usage** reports memory as the **working set** (not RSS or total allocated), measured as a `Quantity` object
- This is a **read-only** resource — only `GET` (list and read) operations are available; no create/update/delete

## Commands and Syntax

```bash
# List metrics for all nodes (via API)
GET /apis/metrics.k8s.io/v1beta1/nodes

# Get metrics for a specific node
GET /apis/metrics.k8s.io/v1beta1/nodes/{name}

# Equivalent CLI commands
oc top node
oc top node <node-name>

# Direct API access via oc
oc get --raw /apis/metrics.k8s.io/v1beta1/nodes | jq
oc get --raw /apis/metrics.k8s.io/v1beta1/nodes/<node-name> | jq
```

## Relationships
- **Metrics Server** — must be running in the cluster to serve this API (deployed by default in OpenShift)
- **PodMetrics** — sibling resource that provides the same kind of metrics at the pod level
- **Horizontal Pod Autoscaler (HPA)** — consumes metrics from this API group for scaling decisions
- **Monitoring stack (Prometheus)** — provides richer, historical metrics; NodeMetrics only provides point-in-time snapshots
- **`oc top node`** — CLI command that reads from this API endpoint

## Exam-Relevant Points
- The API group is `metrics.k8s.io/v1beta1` — distinct from the core API
- NodeMetrics is **read-only** (GET only); you cannot POST or PUT metrics
- Memory usage reported is the **working set**, not RSS
- The `timestamp` and `window` fields define the time interval for metric collection
- The Metrics API must be available (via metrics-server) for `oc top node` to work
- Know the endpoint paths: `/apis/metrics.k8s.io/v1beta1/nodes` and `/apis/metrics.k8s.io/v1beta1/nodes/{name}`

