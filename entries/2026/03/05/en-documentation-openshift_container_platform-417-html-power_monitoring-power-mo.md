---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/power_monitoring/power-monitoring-api-reference_power-monitoring-references
source: sources/en-documentation-openshift_container_platform-417-html-power_monitoring-power-mo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:26

## Overview
This page documents the PowerMonitor API reference for OpenShift Container Platform 4.17's power monitoring feature. PowerMonitor is a Custom Resource (CR) that defines the desired state for Kepler-based power monitoring across cluster nodes. Power monitoring is a **Technology Preview** feature, not supported for production use.

## Key Concepts
- **PowerMonitor** is the custom resource schema for the power monitoring API, using apiVersion `kepler.system.sustainable.computing.io/v1alpha1`
- **Kepler** (Kubernetes Efficient Power Level Exporter) is the underlying technology that provides power attribution and monitoring
- The CR follows standard Kubernetes patterns with `spec` (desired state) and `status` (observed state) sections
- Status tracks scheduling state similarly to a DaemonSet — reporting desired, current, misscheduled, ready, available, and unavailable node counts
- Standard Kubernetes conditions are used for status reporting (types like `Reconciled` or `Available` with `True`/`False`/`Unknown` status)

## Commands and Syntax
```yaml
apiVersion: kepler.system.sustainable.computing.io/v1alpha1
kind: PowerMonitor
metadata:
  name: <name>
spec:
  kepler: {}    # Required object defining Kepler configuration
```

Key status fields:
- `status.conditions[]` — standard condition array (lastTransitionTime, message, reason, status, type)
- `status.kepler` — DaemonSet-like scheduling metrics (currentNumberScheduled, desiredNumberScheduled, numberMisscheduled, numberReady)

## Relationships
- **Power Monitoring Operator** — manages the PowerMonitor CR lifecycle
- **Kepler** — the data-collection agent deployed as a DaemonSet across nodes
- **DaemonSet pattern** — status fields mirror DaemonSet status (scheduled/ready/available counts per node)
- **Technology Preview** — falls under Red Hat's Tech Preview support scope, not production SLA

## Exam-Relevant Points
- Power monitoring is **Technology Preview only** — not supported under production SLAs
- The API group is `kepler.system.sustainable.computing.io/v1alpha1` (alpha-level API)
- The `spec.kepler` field is the only required spec field
- Status conditions use standard Kubernetes condition semantics (True/False/Unknown)
- The power-monitor pod runs as a DaemonSet (one pod per node), evidenced by the scheduling-related status fields

