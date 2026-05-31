---
source_url: https://docs.redhat.com/en/documentation/monitoring_stack_for_red_hat_openshift/4.17/html/managing_alerts/managing-alerts-as-an-administrator
source: sources/en-documentation-monitoring_stack_for_red_hat_openshift-417-html-managing_alerts.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:12

## Overview
This page covers how OpenShift Container Platform administrators manage alerts, silences, and alerting rules through the web console's Alerting UI. It details navigating the Administrator perspective, creating and modifying alerting rules for both core platform and user-defined projects, and managing silences to suppress alert notifications.

## Key Concepts
- **Alerting UI** has three main pages: **Alerts**, **Silences**, and **Alerting rules**, accessed via **Observe → Alerting** in the Administrator perspective
- **Silences** suppress alert notifications for a defined duration; they are replicated across Alertmanager pods but can be lost without persistent storage
- **Editing a silence** expires the existing one and creates a new one with updated configuration
- **Expired silences** cannot be deleted; they are garbage collected after **120 hours**
- Two resource types for platform alerting rules:
  - **`AlertingRule`** (apiVersion: `monitoring.openshift.io/v1`) — for creating new platform alerting rules
  - **`AlertRelabelConfig`** (apiVersion: `monitoring.openshift.io/v1`) — for modifying/relabeling existing platform alerts before Alertmanager routes them
- **`PrometheusRule`** (apiVersion: `monitoring.coreos.com/v1`) — for user-defined project alerting rules
- Both `AlertingRule` and `AlertRelabelConfig` **must** be created in the `openshift-monitoring` namespace
- `PrometheusRule` resources go in the user's project namespace
- A **project label is automatically enforced** on user-defined alerting rules, even if a rule with the same name exists in another project

## Commands and Syntax

**Create a platform alerting rule (`AlertingRule`):**
```yaml
apiVersion: monitoring.openshift.io/v1
kind: AlertingRule
metadata:
  name: example
  namespace: openshift-monitoring  # MUST be openshift-monitoring
spec:
  groups:
  - name: example-rules
    rules:
    - alert: ExampleAlert
      for: 1m
      expr: vector(1)
      labels:
        severity: warning
      annotations:
        message: This is an example alert.
```
```bash
oc apply -f example-alerting-rule.yaml
```

**Modify platform alerts with `AlertRelabelConfig`:**
```yaml
apiVersion: monitoring.openshift.io/v1
kind: AlertRelabelConfig
metadata:
  name: watchdog
  namespace: openshift-monitoring  # MUST be openshift-monitoring
spec:
  configs:
  - sourceLabels: [alertname,severity]
    regex: "Watchdog;none"
    targetLabel: severity
    replacement: critical
    action: Replace
```
Relabel actions: `Replace` (default), `Keep`, `Drop`, `HashMod`, `LabelMap`, `LabelDrop`, `LabelKeep`

**Create a user-defined project alerting rule (`PrometheusRule`):**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: example-alert
  namespace: ns1
spec:
  groups:
  - name: example
    rules:
    - alert: VersionAlert
      for: 1m
      expr: version{job="prometheus-example-app"} == 0
      labels:
        severity: warning
      annotations:
        message: This is an example alert.
```

**Remove a user-defined alerting rule:**
```bash
oc -n <namespace> delete prometheusrule <alerting_rule>
```

## Relationships
- **Alertmanager** receives and routes alerts; silences and `AlertRelabelConfig` modify what Alertmanager processes
- **Persistent storage for Alertmanager** is required to prevent silence loss across pod restarts
- **User-defined monitoring** must be enabled before creating `PrometheusRule` resources
- **RBAC roles**: `cluster-admin` for full access; `cluster-monitoring-view` + `monitoring-alertmanager-edit` for non-admin silence management; `monitoring-rules-edit` for managing user-defined alerting rules
- Platform alerting rules use the `monitoring.openshift.io/v1` API; user-defined rules use the `monitoring.coreos.com/v1` (Prometheus Operator) API

## Exam-Relevant Points
- `AlertingRule` and `AlertRelabelConfig` resources **must** be in the `openshift-monitoring` namespace — they are silently rejected otherwise
- Platform alerting rules use `kind: AlertingRule`; user-defined project rules use `kind: PrometheusRule` — different API groups
- `AlertRelabelConfig` modifies alerts **before** Alertmanager routes them (not after)
- A silence **requires a comment** before it can be saved
- Expired silences are garbage collected after **120 hours**
- Silences are **replicated across Alertmanager pods** but require persistent storage to survive pod restarts
- Non-admin users need both `cluster-monitoring-view` and `monitoring-alertmanager-edit` roles to manage silences
- Non-admin users need the `monitoring-rules-edit` role to create alerting rules in their projects
- If you create a custom `AlertingRule` based on an existing platform rule, you should **silence the original** to avoid conflicting alerts
- Alerting rules require `alert`, `for`, `expr`, `labels.severity`, and `annotations.message` fields

