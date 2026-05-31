---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/monitoring-apis
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-monitorin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:18

## Overview
This page catalogs the Kubernetes Custom Resource Definitions (CRDs) that comprise the OpenShift Container Platform 4.17 Monitoring API surface. These APIs, primarily from the `monitoring.coreos.com`, `monitoring.openshift.io`, and `metrics.k8s.io` API groups, define how monitoring components (Prometheus, Alertmanager, Thanos) are deployed and configured, how alerts and recording rules are managed, and how metrics are collected from pods, services, and nodes.

## Key Concepts
- **Alertmanager** (`monitoring.coreos.com/v1`) — Describes an Alertmanager cluster deployment
- **AlertmanagerConfig** (`monitoring.coreos.com/v1beta1`) — Configures alert grouping, inhibition, and notification routing to external systems
- **AlertRelabelConfig** (`monitoring.openshift.io/v1`) — Defines relabel configs for alerts; OpenShift-specific, Compatibility Level 1 (stable)
- **AlertingRule** (`monitoring.openshift.io/v1`) — OpenShift-specific resource for user-defined alerting rules; **recording rules are NOT allowed**, only alerting rules. Creates a corresponding `PrometheusRule` in `openshift-monitoring` namespace
- **PodMonitor** (`monitoring.coreos.com/v1`) — Defines monitoring targets by selecting pods
- **Probe** (`monitoring.coreos.com/v1`) — Defines monitoring for static targets or ingresses (blackbox-style probing)
- **ServiceMonitor** (`monitoring.coreos.com/v1`) — Defines monitoring targets by selecting services
- **Prometheus** (`monitoring.coreos.com/v1`) — Defines a Prometheus deployment
- **PrometheusRule** (`monitoring.coreos.com/v1`) — Defines both recording and alerting rules (upstream type)
- **ThanosRuler** (`monitoring.coreos.com/v1`) — Defines a ThanosRuler deployment
- **NodeMetrics / PodMetrics** (`metrics.k8s.io/v1beta1`) — Resource usage metrics for nodes and pods

## Commands and Syntax
No specific CLI commands on this page. These are all Kubernetes API object types, interacted with via:
```bash
oc get alertingrules
oc get servicemonitors
oc get prometheusrules -n openshift-monitoring
oc get podmonitors
oc get alertmanagerconfigs
oc top nodes    # uses NodeMetrics API
oc top pods     # uses PodMetrics API
```

## Relationships
- **AlertingRule → PrometheusRule**: Each `AlertingRule` auto-creates a `PrometheusRule` in `openshift-monitoring`
- **ServiceMonitor / PodMonitor → Prometheus**: Define scrape targets that Prometheus discovers
- **AlertmanagerConfig → Alertmanager**: Configures routing/notification for the Alertmanager cluster
- **Prometheus → Alertmanager**: Prometheus sends firing alerts to Alertmanager
- **ThanosRuler**: Evaluates rules against Thanos (used for multi-cluster/long-term storage scenarios)
- **metrics.k8s.io** resources power `oc top` and HorizontalPodAutoscaler decisions

## Exam-Relevant Points
- **AlertingRule is OpenShift-specific** (`monitoring.openshift.io/v1`) — cluster admins must use this instead of raw `PrometheusRule` for platform monitoring alerts
- **AlertingRule does NOT support recording rules** — only alerting rules are permitted
- **AlertingRule creates a PrometheusRule in `openshift-monitoring` namespace** automatically
- **Two API groups**: `monitoring.coreos.com` (upstream prometheus-operator) vs `monitoring.openshift.io` (OpenShift-specific wrappers)
- **AlertmanagerConfig is v1beta1** — still beta, unlike most other monitoring CRDs which are v1
- **ServiceMonitor vs PodMonitor**: ServiceMonitor selects services; PodMonitor selects pods directly
- **Compatibility Level 1** on OpenShift-specific APIs means stable for at least 12 months or 3 minor releases
- Metrics API (`metrics.k8s.io/v1beta1`) provides `NodeMetrics` and `PodMetrics` — these back `oc top` commands

