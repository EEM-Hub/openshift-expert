---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/prometheusrule-monitoring-coreos-com-v1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-prometheu.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:20



## Overview
The PrometheusRule custom resource (`monitoring.coreos.com/v1`) defines recording and alerting rules for Prometheus instances in OpenShift Container Platform. It allows users to declaratively specify PromQL-based rules organized into rule groups, which Prometheus evaluates to generate alerts or pre-computed time series.

## Key Concepts
- **PrometheusRule** is a namespaced custom resource of type `object` with a required `spec` field
- **Rule Groups** (`.spec.groups[]`) are lists of sequentially evaluated recording and alerting rules; each group requires a `name`
- **Rules** (`.spec.groups[].rules[]`) require an `expr` (PromQL expression) and must set exactly one of `record` or `alert`
- **Alerting rules** use `alert` (name), `for` (firing duration threshold), `keep_firing_for` (continue firing after condition clears), and `annotations`
- **Recording rules** use `record` to define the output metric name
- **`interval`** on a rule group controls how often rules in that group are evaluated
- **`limit`** restricts the number of alerts/series a rule can produce (requires Prometheus >= 2.31)
- **`labels`** can be added or overwritten on both alerting and recording rules
- **`keep_firing_for`** keeps an alert firing after its condition clears — useful for flap prevention
- **`partial_response_strategy`** is only relevant for ThanosRuler, ignored by Prometheus

## Commands and Syntax
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: example-rules
  namespace: my-namespace
spec:
  groups:
  - name: example-group
    interval: 30s
    rules:
    - alert: HighMemoryUsage
      expr: node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes < 0.1
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "Memory usage is above 90%"
    - record: job:http_requests:rate5m
      expr: rate(http_requests_total[5m])
      labels:
        team: frontend
```

**API Endpoints:**
- `GET /apis/monitoring.coreos.com/v1/prometheusrules` — list all PrometheusRules cluster-wide
- `GET /apis/monitoring.coreos.com/v1/namespaces/{namespace}/prometheusrules` — list in namespace
- `POST /apis/monitoring.coreos.com/v1/namespaces/{namespace}/prometheusrules` — create
- `GET/PUT/PATCH/DELETE /apis/monitoring.coreos.com/v1/namespaces/{namespace}/prometheusrules/{name}` — CRUD on specific rule

**Field validation options** (on POST/PUT/PATCH): `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict`

## Relationships
- **Prometheus / Thanos Ruler**: PrometheusRule resources are consumed by Prometheus or ThanosRuler instances to load rule definitions
- **Alertmanager**: Alerting rules defined here generate alerts that are sent to Alertmanager for routing and notification
- **Monitoring stack**: Part of the `monitoring.coreos.com` API group alongside Prometheus, Alertmanager, ServiceMonitor, and PodMonitor CRDs
- **PromQL**: Rules use PromQL expressions, linking to metrics collected via ServiceMonitor/PodMonitor

## Exam-Relevant Points
- PrometheusRule belongs to API group `monitoring.coreos.com/v1` — not a core Kubernetes resource
- A rule must set exactly **one** of `record` or `alert`, never both
- The `expr` field is **required** on every rule
- The `name` field is **required** on every rule group
- `for` controls how long a condition must be true before an alert fires (pending → firing transition)
- `keep_firing_for` is distinct from `for` — it controls how long an alert **continues** firing after the condition clears
- PrometheusRule is **namespace-scoped** (created within a namespace, not cluster-wide)
- `limit` on rule groups requires Prometheus >= 2.31
- `dryRun: All` can be used on create/update/delete operations to validate without persisting

