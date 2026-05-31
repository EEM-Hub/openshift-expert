---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/observability-for-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-obs.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:28

## Overview
This page covers observability configuration for hosted control planes (HCP) in OpenShift Container Platform 4.17. It explains how to configure metrics collection using metrics sets, how to enable and customize monitoring dashboards on the management cluster for each hosted cluster managed by the HyperShift Operator.

## Key Concepts
- **Hosted control planes** create `ServiceMonitor` resources in each control plane namespace for Prometheus to scrape metrics
- **Metrics relabelings** on ServiceMonitors define which metrics are included/excluded per component
- **Three metrics sets** control the volume of metrics produced:
  - **Telemetry** — smallest set, default, covers only telemetry needs
  - **SRE** — includes metrics for alerting and troubleshooting control plane components
  - **All** — every metric that standalone OCP control plane components produce
- The **SRE metrics set** is configured via a ConfigMap named `sre-metric-set` with RelabelConfigs organized by component
- **Monitoring dashboards** are per-hosted-cluster dashboards created automatically in the management cluster's `openshift-config-managed` namespace
- Dashboard ConfigMaps are named `cp-<hosted_cluster_namespace>-<hosted_cluster_name>`
- Dashboard template is stored in `monitoring-dashboard-template` ConfigMap in the `hypershift` namespace

## Commands and Syntax

**Set the metrics set on the HyperShift Operator:**
```bash
oc set env -n hypershift deployment/operator METRICS_SET=All
```

**Enable monitoring dashboards via ConfigMap:**
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: hypershift-operator-install-flags
  namespace: local-cluster
data:
  installFlagsToAdd: "--monitoring-dashboards --metrics-set=All"
  installFlagsToRemove: ""
```

**Resulting environment variable on the Operator deployment:**
```yaml
- name: MONITORING_DASHBOARDS
  value: "1"
```

**Dashboard template replacement variables:**
| Placeholder | Replaced With |
|---|---|
| `__NAME__` | Hosted cluster name |
| `__NAMESPACE__` | Hosted cluster namespace |
| `__CONTROL_PLANE_NAMESPACE__` | Namespace of control plane pods |
| `__CLUSTER_ID__` | UUID of hosted cluster (matches `_id` label) |

**SRE metrics set components that can be configured:**
`etcd`, `kubeAPIServer`, `kubeControllerManager`, `openshiftAPIServer`, `openshiftControllerManager`, `openshiftRouteControllerManager`, `cvo`, `olm`, `catalogOperator`, `registryOperator`, `nodeTuningOperator`, `controlPlaneOperator`, `hostedClusterConfigOperator`

## Relationships
- **HyperShift Operator** — manages the lifecycle of dashboards and metrics configuration for hosted clusters
- **Prometheus / monitoring stack** — consumes the ServiceMonitor resources; metrics set choice directly impacts its resource requirements
- **Management cluster console** — where dashboards are viewed (Observe → Dashboards)
- **Grafana** — dashboard template uses Grafana panel format
- Relates to broader **hosted control planes architecture** where control planes run as pods in the management cluster

## Exam-Relevant Points
- Default metrics set is **Telemetry** (smallest)
- Three metrics sets: **Telemetry**, **SRE**, **All**
- Metrics set is configured via the `METRICS_SET` environment variable on the HyperShift Operator deployment in the `hypershift` namespace
- SRE metrics set uses a ConfigMap named `sre-metric-set` with key `config`
- Monitoring dashboards are enabled via the `hypershift-operator-install-flags` ConfigMap in the `local-cluster` namespace
- Dashboard ConfigMaps are created in `openshift-config-managed` namespace with naming pattern `cp-<namespace>-<name>`
- Deleting a hosted cluster automatically deletes its dashboard
- Dashboard template is customizable via the `monitoring-dashboard-template` ConfigMap in the `hypershift` namespace

