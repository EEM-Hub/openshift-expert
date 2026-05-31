---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/alertingrule-monitoring-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-alertingr.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:16



## Overview

The `AlertingRule` resource (`monitoring.openshift.io/v1`) is the OpenShift-supported method for cluster admins to create custom Prometheus alerting rules based on metrics from the platform monitoring stack. It wraps the upstream `PrometheusRule` type with OpenShift-specific validation and defaults, and only permits alerting rules (not recording rules). Each `AlertingRule` generates a corresponding `PrometheusRule` in the `openshift-monitoring` namespace.

## Key Concepts

- **AlertingRule vs PrometheusRule**: OpenShift requires admins to use `AlertingRule` instead of the upstream `PrometheusRule` directly; OpenShift auto-generates a `PrometheusRule` from each `AlertingRule`
- **No recording rules**: Only alerting rules are allowed — recording rules are explicitly prohibited in this resource
- **API group**: `monitoring.openshift.io/v1`
- **Compatibility level 1**: Stable within a major release for minimum 12 months or 3 minor releases
- **Rule groups**: The unit of Prometheus parallel processing; rules within a group are evaluated sequentially, but groups themselves can run in parallel
- **Evaluation interval**: Defaults to `global.evaluation_interval` in Prometheus config (default 30s) if not set per group
- **`for` field**: Defines how long an alert must return results before transitioning from `pending` to `firing`
- **`expr` field**: PromQL expression evaluated each cycle; can be a string or simple integer (e.g., `1` for always-firing watchdog alerts)
- **Labels vs Annotations**: Labels are short identifying values for querying (e.g., `severity: warning`); annotations store longer info like descriptions or runbook links
- **Metrics sources**: Commonly used with `node_exporter` (machine-level metrics) and `kube-state-metrics` (Kubernetes usage metrics)

## Commands and Syntax

```yaml
apiVersion: monitoring.openshift.io/v1
kind: AlertingRule
metadata:
  name: example-alerting-rule
  namespace: openshift-monitoring
spec:
  groups:
    - name: my-alert-group
      interval: "30s"          # optional, defaults to global evaluation interval
      rules:
        - alert: HighPendingCSR
          expr: "mapi_current_pending_csr > mapi_max_pending_csr"
          for: "5m"
          labels:
            severity: warning
          annotations:
            description: "Too many pending CSRs"
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/monitoring.openshift.io/v1/alertingrules` | GET (list all) |
| `/apis/monitoring.openshift.io/v1/namespaces/{ns}/alertingrules` | GET, POST, DELETE (collection) |
| `/apis/monitoring.openshift.io/v1/namespaces/{ns}/alertingrules/{name}` | GET, PUT, PATCH, DELETE |
| `.../alertingrules/{name}/status` | GET, PUT, PATCH |

## Relationships

- **PrometheusRule**: Each `AlertingRule` generates a `PrometheusRule` in `openshift-monitoring`; the relationship is tracked in `.status.prometheusRule.name`
- **Platform Monitoring Stack**: Targets the Prometheus instance in `openshift-monitoring` namespace
- **node_exporter / kube-state-metrics**: Common metric sources for custom alerting rules
- **Alertmanager**: Fires alerts are forwarded to Alertmanager for routing and notification
- **AlertRelabelConfig**: Related API for modifying alert labels before they reach Alertmanager

## Exam-Relevant Points

- `AlertingRule` is the **only supported method** for cluster admins to create custom alerts on the platform monitoring stack — not `PrometheusRule` directly
- **Recording rules are not allowed** in `AlertingRule` — only alerting rules
- The generated `PrometheusRule` always lives in the `openshift-monitoring` namespace
- Required fields: `spec.groups[].name`, `spec.groups[].rules[].alert`, and `spec.groups[].rules[].expr`
- Rule groups are the unit of parallel processing; rules within a group run sequentially
- The `for` duration controls pending-to-firing transition time
- Default evaluation interval is 30 seconds unless overridden

