---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/alertrelabelconfig-monitoring-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-alertrela.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:17



## Overview

The `AlertRelabelConfig` is an OpenShift-specific custom resource (`monitoring.openshift.io/v1`) that defines a set of relabel configurations for alerts. It allows dynamic rewriting of alert label sets before they are sent to receivers, using Prometheus-style relabeling rules. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **AlertRelabelConfig** is a namespaced resource that applies relabeling rules to alerts processed by the OpenShift monitoring stack.
- The `spec.configs` field contains an ordered array of relabel configs that are **evaluated sequentially**.
- Each relabel config entry supports Prometheus-standard relabeling semantics (same as `alert_relabel_configs` in Prometheus configuration).
- **Supported actions**: `Replace` (default), `Keep`, `Drop`, `HashMod`, `LabelMap`, `LabelDrop`, `LabelKeep`.
- **sourceLabels**: selects values from existing labels, concatenated with `separator` (default `;`), and matched against `regex`.
- **targetLabel**: the label written to in `Replace` and `HashMod` actions.
- **regex** default: `(.*)` — matches everything.
- **replacement** default: `$1` — uses first capture group.
- The `status.conditions` field follows the standard Kubernetes condition pattern (`type`, `status`, `reason`, `message`, `lastTransitionTime`, `observedGeneration`).

## Commands and Syntax

**API Group/Version:** `monitoring.openshift.io/v1`

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/monitoring.openshift.io/v1/alertrelabelconfigs` | GET (list all) |
| `/apis/monitoring.openshift.io/v1/namespaces/{namespace}/alertrelabelconfigs` | GET, POST, DELETE (collection) |
| `/apis/monitoring.openshift.io/v1/namespaces/{namespace}/alertrelabelconfigs/{name}` | GET, PUT, PATCH, DELETE |
| `.../alertrelabelconfigs/{name}/status` | GET, PUT, PATCH |

**Example relabel config structure:**
```yaml
apiVersion: monitoring.openshift.io/v1
kind: AlertRelabelConfig
metadata:
  name: example
  namespace: openshift-monitoring
spec:
  configs:
  - sourceLabels: [alertname]
    regex: "Watchdog"
    action: Drop
  - sourceLabels: [severity]
    targetLabel: severity
    regex: "warning"
    replacement: "info"
    action: Replace
```

## Relationships

- **Prometheus/Alertmanager**: Uses the same relabeling semantics as Prometheus `alert_relabel_configs` — applied after alerting rules fire but before alerts reach Alertmanager.
- **OpenShift Monitoring Stack**: Part of the `monitoring.openshift.io` API group, managed by the Cluster Monitoring Operator.
- **AlertmanagerConfig**: Complementary resource — AlertRelabelConfig modifies alert labels *before* routing, while AlertmanagerConfig controls routing and receivers *after*.
- **PrometheusRule**: Defines the alerting rules that generate alerts; AlertRelabelConfig post-processes those alerts.

## Exam-Relevant Points

- `AlertRelabelConfig` is an **OpenShift-specific** CRD (not upstream Prometheus/Kubernetes) under `monitoring.openshift.io/v1`.
- The `spec.configs` array is **required** and is evaluated **sequentially** (order matters).
- Default action is `Replace`; valid actions are: `Replace`, `Keep`, `Drop`, `HashMod`, `LabelMap`, `LabelDrop`, `LabelKeep`.
- `sourceLabels` is **not allowed** with `LabelKeep` and `LabelDrop` actions; `targetLabel` is **required** for `Replace` and `HashMod` but **forbidden** for `LabelKeep` and `LabelDrop`.
- The resource is **namespaced** — it is created within a specific namespace.
- Compatibility Level 1 = stable API guaranteed for 12 months or 3 minor releases.
- The `dryRun` parameter is supported on mutating operations (POST, PUT, PATCH, DELETE) with valid value `All`.

