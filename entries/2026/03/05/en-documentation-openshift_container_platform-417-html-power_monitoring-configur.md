---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/power_monitoring/configuring-power-monitoring
source: sources/en-documentation-openshift_container_platform-417-html-power_monitoring-configur.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:26

## Overview
This page covers configuring and monitoring power consumption in OpenShift using the **PowerMonitor** custom resource, which deploys **Kepler** (Kubernetes Efficient Power Level Exporter) to expose energy metrics at node, pod, container, process, and VM levels. Power monitoring is a **Technology Preview** feature in OCP 4.17.

## Key Concepts
- **PowerMonitor** is a CRD managed by the Power Monitoring Operator
- The PowerMonitor instance **must be named `power-monitor`** — all other names are rejected by the operator webhook
- **Kepler** is the underlying exporter deployed as a DaemonSet across nodes
- Security mode defaults to **RBAC** with TLS encryption; can be set to `none` for unrestricted access
- Metric levels control granularity: `node`, `pod`, `vm`, `container`, `process`
- Default metric levels are `node`, `pod`, and `vm`
- **Technology Preview** — not supported under production SLAs

## Commands and Syntax

**PowerMonitor resource spec fields:**

| Field | Default |
|-------|---------|
| `deployment.nodeSelector` | `kubernetes.io/os: linux` |
| `deployment.tolerations` | `operator: "Exists"` |
| `deployment.security.mode` | `rbac` |
| `deployment.security.allowedSANames` | `openshift-user-workload-monitoring:prometheus-user-workload` |
| `config.logLevel` | `info` |
| `config.metricLevels` | `[node, pod, vm]` |
| `config.staleness` | `500ms` |
| `config.sampleRate` | `5s` |
| `config.maxTerminated` | `500` |

**Example resource:**
```yaml
apiVersion: v1alpha1
kind: PowerMonitor
metadata:
  name: power-monitor
spec:
  kepler:
    deployment:
      nodeSelector:
        kubernetes.io/os: linux
      tolerations:
        - key: key1
          operator: Equal
          value: value1
          effect: NoSchedule
      security:
        mode: rbac
        allowedSANames:
          - openshift-user-workload-monitoring:prometheus-user-workload
    config:
      logLevel: info
      metricLevels: [node, pod, vm]
      staleness: 1s
      sampleRate: 10s
      maxTerminated: 1000
```

**Status fields to monitor:**
- `status.conditions` — health/reconciliation state (`Reconciled`, `Available`)
- `status.currentNumberScheduled` — nodes currently running Kepler
- `status.desiredNumberScheduled` — target number of nodes

## Relationships
- **Power Monitoring Operator** — manages the PowerMonitor CRD lifecycle and webhook validation
- **User Workload Monitoring** — default RBAC configuration allows `prometheus-user-workload` service account to scrape Kepler metrics
- **DaemonSets** — Kepler runs as a DaemonSet; nodeSelector and tolerations control scheduling
- **Kepler project** (Kubernetes Efficient Power Level Exporter) — upstream open-source project providing the energy metrics exporter

## Exam-Relevant Points
- Power monitoring is **Technology Preview** — not for production use
- The PowerMonitor instance **must** be named `power-monitor` (enforced by webhook)
- Default security mode is `rbac`, not `none`
- Default metric levels are `node`, `pod`, `vm` (not `container` or `process`)
- `maxTerminated: 0` disables terminated workload tracking; negative values track unlimited
- Default sample rate is **5 seconds**, staleness is **500 milliseconds**
- Kepler pods are scheduled only on Linux nodes by default (`kubernetes.io/os: linux`)
- The full API group is `kepler.system.sustainable.computing.io/v1alpha1`

