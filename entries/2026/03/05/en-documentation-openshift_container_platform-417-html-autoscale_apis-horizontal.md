---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/autoscale_apis/horizontalpodautoscaler-autoscaling-v2
source: sources/en-documentation-openshift_container_platform-417-html-autoscale_apis-horizontal.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:28

## Overview

The HorizontalPodAutoscaler (HPA) is a Kubernetes/OpenShift resource in the `autoscaling/v2` API group that automatically adjusts the replica count of any scalable resource (Deployments, ReplicaSets, etc.) based on observed metrics. It calculates desired replicas by comparing current metric values against target values and supports multiple metric types including CPU, memory, custom, and external metrics.

## Key Concepts

- **API group/version**: `autoscaling/v2` — this is the full-featured HPA API (not the older `autoscaling/v1`)
- **Required spec fields**: `scaleTargetRef` (what to scale) and `maxReplicas` (upper bound)
- **minReplicas** defaults to 1; can be set to 0 only with the `HPAScaleToZero` alpha feature gate AND at least one Object or External metric configured
- **Default metric**: If no metrics are specified, defaults to **80% average CPU utilization**
- **Replica calculation**: `desiredReplicas = currentReplicas × (currentMetricValue / targetMetricValue)`
- **Metrics must be inversely proportional to pod count** — they must decrease as pods increase
- **When multiple metrics are specified, the maximum replica count across all metrics wins**
- **Five metric source types**:
  - `Resource` — built-in CPU/memory per pod
  - `ContainerResource` — CPU/memory for a specific container (requires `HPAContainerMetrics` feature gate)
  - `Pods` — custom per-pod metrics, averaged across pods
  - `Object` — metric from a specific Kubernetes object (e.g., Ingress hits-per-second)
  - `External` — metric not tied to any Kubernetes object (e.g., cloud queue length)
- **MetricTarget types**: `Utilization` (percentage of request), `Value` (absolute), `AverageValue` (per-pod average)
- **`averageUtilization` is only valid for Resource metric source type**
- **Behavior configuration** controls scaling velocity separately for scaleUp and scaleDown:
  - **stabilizationWindowSeconds**: prevents flapping by choosing the safest value within the window
    - Scale up default: **0 seconds** (no stabilization)
    - Scale down default: **300 seconds** (5 minutes)
    - Maximum: 3600 seconds (1 hour)
  - **selectPolicy**: `Max` (default), `Min`, or `Disabled` — selects which policy to apply
  - **policies[]**: each policy has `type`, `value`, and `periodSeconds` (1–1800 seconds / 30 min max)
- **scaleTargetRef** uses `CrossVersionObjectReference` with `kind`, `name`, and optional `apiVersion`

## Commands and Syntax

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: example-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Pods
    pods:
      metric:
        name: requests-per-second
      target:
        type: AverageValue
        averageValue: "1k"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Pods
        value: 4
        periodSeconds: 60
      selectPolicy: Max
```

**Status fields** (read-only, set by the controller):
- `currentReplicas`, `desiredReplicas`, `lastScaleTime`
- `currentMetrics[]` — last observed values for each configured metric
- `conditions[]` — with `type`, `status` (True/False/Unknown), `reason`, `message`

## Relationships

- **Targets**: Deployments, ReplicaSets, StatefulSets, or any resource implementing the scale subresource
- **Metrics Server**: Requires a metrics source (metrics-server for Resource metrics, Prometheus adapter or similar for custom/external)
- **Cluster Autoscaler**: HPA scales pods; when nodes are exhausted, the Cluster Autoscaler adds nodes
- **VPA (Vertical Pod Autoscaler)**: Complementary — VPA adjusts resource requests/limits, HPA adjusts replica count. Avoid using both on the same resource metric
- **Feature gates**: `HPAScaleToZero` (scale to 0 replicas), `HPAContainerMetrics` (per-container metrics)

## Exam-Relevant Points

- HPA uses `autoscaling/v2` (v2 supports multiple metrics and custom metrics; v1 only supports CPU)
- `scaleTargetRef` and `maxReplicas` are **required**; `minReplicas` defaults to 1
- Default metric when none specified: **80% average CPU utilization**
- Scale-down stabilization window defaults to **300 seconds**; scale-up defaults to **0**
- `minReplicas: 0` requires **both** the `HPAScaleToZero` feature gate **and** at least one Object or External metric
- `ContainerResource` metric type requires the `HPAContainerMetrics` feature gate
- When multiple metrics are defined, HPA uses the **maximum** calculated replica count
- `averageUtilization` is only valid for `Resource` type metrics (percentage of pod's resource request)
- Policy `periodSeconds` maximum is **1800** (30 min); stabilization window maximum is **3600** (1 hour)
- `selectPolicy` defaults to `Max` — the policy allowing the most change is used

