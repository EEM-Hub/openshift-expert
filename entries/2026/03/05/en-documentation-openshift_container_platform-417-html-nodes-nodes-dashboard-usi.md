---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/nodes-dashboard-using
source: sources/en-documentation-openshift_container_platform-417-html-nodes-nodes-dashboard-usi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:55

## Overview

The Node Metrics Dashboard in OpenShift Container Platform is a visual analytics tool accessible from the Administrator perspective that helps identify potential pod scaling issues by monitoring workload distributions, resource consumption, and system component health (CRI-O and Kubelet) across nodes.

## Key Concepts

- Dashboard is organized into four categories: **Critical**, **Outliers**, **Average durations**, and **Number of Operations**
- **Critical** metrics identify node issues that could cause system instability
- **Outliers** show processes with runtimes outside the 95th percentile
- **Average durations** track how long system components take to process operations
- **Number of operations** helps identify load balance and efficiency changes
- If no data appears under Critical, no anomalies were detected — dashboard is working as intended
- System reserved resources = total capacity minus allocatable (what's set aside for system daemons)
- RSS (Resident Set Size) = portion of memory held in RAM, used as the memory usage metric

## Critical Metrics and Thresholds

| Metric | Threshold | What It Measures |
|--------|-----------|-----------------|
| Top 3 OOM kill containers | Last 24h | Containers consuming excessive memory |
| Image pull failure rate | Last 1h | Ratio of failed to total image pulls |
| System reserved memory utilization | ≥ 80% | Total system.slice memory vs reserved |
| Kubelet reserved memory utilization | ≥ 50% | kubelet.service memory vs reserved |
| CRI-O reserved memory utilization | ≥ 50% | crio.service memory vs reserved |
| System reserved CPU utilization | ≥ 80% | Total system.slice CPU vs reserved |
| Kubelet reserved CPU utilization | ≥ 50% | kubelet.service CPU vs reserved |
| CRI-O reserved CPU utilization | ≥ 50% | crio.service CPU vs reserved |

## Commands and Syntax

**Key PromQL queries:**

```promql
# Top 3 OOM kill containers (last day)
topk(3, sum(increase(container_runtime_crio_containers_oom_count_total[1d])) by (name))

# Image pull failure rate (last hour)
rate(container_runtime_crio_image_pulls_failure_total[1h]) / (rate(container_runtime_crio_image_pulls_success_total[1h]) + rate(container_runtime_crio_image_pulls_failure_total[1h]))

# System reserved memory > 80%
sum by (node) (container_memory_rss{id="/system.slice"}) / sum by (node) (kube_node_status_capacity{resource="memory"} - kube_node_status_allocatable{resource="memory"}) * 100 >= 80

# Kubelet reserved memory > 50%
sum by (node) (container_memory_rss{id="/system.slice/kubelet.service"}) / sum by (node) (kube_node_status_capacity{resource="memory"} - kube_node_status_allocatable{resource="memory"}) * 100 >= 50

# CRI-O reserved memory > 50%
sum by (node) (container_memory_rss{id="/system.slice/crio.service"}) / sum by (node) (kube_node_status_capacity{resource="memory"} - kube_node_status_allocatable{resource="memory"}) * 100 >= 50

# System reserved CPU > 80% (5m rate)
sum by (node) (rate(container_cpu_usage_seconds_total{id="/system.slice"}[5m]) * 100) / sum by (node) (kube_node_status_capacity{resource="cpu"} - kube_node_status_allocatable{resource="cpu"}) >= 80

# Kubelet reserved CPU > 50%
sum by (node) (rate(container_cpu_usage_seconds_total{id="/system.slice/kubelet.service"}[5m]) * 100) / sum by (node) (kube_node_status_capacity{resource="cpu"} - kube_node_status_allocatable{resource="cpu"}) >= 50

# CRI-O reserved CPU > 50%
sum by (node) (rate(container_cpu_usage_seconds_total{id="/system.slice/crio.service"}[5m]) * 100) / sum by (node) (kube_node_status_capacity{resource="cpu"} - kube_node_status_allocatable{resource="cpu"}) >= 50
```

**Accessing the dashboard:** Observe → Dashboards → select "Node cluster" filter

**Customizing queries:** Click Inspect on any metric → modify query parameters → Run query

## Relationships

- **CRI-O**: Container runtime whose resource usage is directly monitored; high utilization affects pod operations
- **Kubelet**: Node agent whose resource consumption is tracked separately from overall system usage
- **System Reserved Resources**: The capacity minus allocatable formula (`kube_node_status_capacity - kube_node_status_allocatable`) is central to all critical queries
- **OOM Kills**: Connects to pod resource limits/requests configuration and node memory pressure
- **Image Pulls**: Relates to networking, registry availability, and node storage
- **Prometheus/Monitoring**: Dashboard is built on Prometheus queries and accessible through the OCP monitoring stack

## Exam-Relevant Points

- The dashboard is accessed from **Administrator perspective** under **Observe → Dashboards → Node cluster**
- System reserved thresholds: **80% for overall system**, **50% for Kubelet and CRI-O individually**
- CRI-O metrics use `container_runtime_crio_*` metric names; system slice metrics use `container_cpu_usage_seconds_total` and `container_memory_rss` with `id="/system.slice"` labels
- Reserved memory formula: `capacity - allocatable` (not total node memory)
- CPU queries use a **5-minute rate** window; OOM queries use **1-day** window; image pull failure uses **1-hour** window
- No data in Critical category means no anomalies — **not** a dashboard malfunction
- OOM kills use the CRI-O specific counter `container_runtime_crio_containers_oom_count_total`
- Remediation actions include: rebalancing workloads, adjusting system reserved settings, increasing node resources, reviewing pod configurations

