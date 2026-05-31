---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/alertmanagerconfig-monitoring-coreos-com-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-alertmana.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:17

## Overview

The `AlertmanagerConfig` resource (`monitoring.coreos.com/v1beta1`) is a Kubernetes custom resource that configures Prometheus Alertmanager within OpenShift Container Platform 4.17. It defines how alerts should be grouped, inhibited, and routed to external notification systems. Each AlertmanagerConfig is namespace-scoped — it only applies to alerts whose `namespace` label matches the namespace where the resource is created.

## Key Concepts

- **AlertmanagerConfig** is a namespaced CRD — configuration is automatically scoped to alerts matching the resource's namespace (enforced by the operator)
- **API Group/Version**: `monitoring.coreos.com/v1beta1` (note: beta API, not v1 stable)
- **Required field**: `spec` is the only required top-level field
- **Four main spec sections**:
  - `receivers[]` — notification integrations (where alerts go)
  - `route` — routing tree definition (how alerts are matched and directed)
  - `inhibitRules[]` — rules to mute alerts when other alerts are already firing
  - `timeIntervals[]` — time-based muting/activation periods
- **Supported receiver types** (notification integrations):
  - Discord, Email, MS Teams (requires Alertmanager >= 0.26.0), OpsGenie, PagerDuty, Pushover, Slack, AWS SNS, Telegram, VictorOps, Webex, Webhook, WeChat
- **Inhibit rules** use `sourceMatch` and `targetMatch` with an `equal` labels list — when source alerts fire, target alerts are muted if the `equal` labels have matching values
- **Match operators**: `=` (equal), `!=` (not equal), `=~` (regex match), `!~` (not regex match); negative operators require Alertmanager >= v0.22.0
- **Secrets must be in the same namespace** as the AlertmanagerConfig and accessible by the Prometheus Operator
- **HTTP client configuration** is shared across receiver types and supports: Authorization headers, BasicAuth, Bearer token, OAuth2, TLS, proxy URL, and redirect following
- **OAuth2 config** requires `clientId`, `clientSecret`, and `tokenUrl`
- **TLS config** supports: CA certificate, client cert, client key, `insecureSkipVerify`, and `serverName` verification

## Commands and Syntax

```yaml
apiVersion: monitoring.coreos.com/v1beta1
kind: AlertmanagerConfig
metadata:
  name: example-config
  namespace: my-namespace
spec:
  route:
    # routing configuration
  receivers:
    - name: "my-receiver"
      slackConfigs: [...]
      webhookConfigs: [...]
  inhibitRules:
    - sourceMatch:
        - name: severity
          matchType: "="
          value: critical
      targetMatch:
        - name: severity
          matchType: "="
          value: warning
      equal:
        - alertname
        - namespace
  timeIntervals:
    - name: "business-hours"
      # time period definitions
```

**Secret reference pattern** (used throughout for credentials):
```yaml
apiURL:
  key: webhook-url       # required
  name: my-secret-name   # effectively required
  optional: false
```

## Relationships

- **Prometheus Operator** — watches AlertmanagerConfig resources and generates the Alertmanager configuration; enforces namespace scoping
- **Alertmanager** — the underlying component being configured; part of the OpenShift monitoring stack
- **Secrets/ConfigMaps** — credentials (API keys, passwords, tokens, TLS certs) are referenced from Kubernetes Secrets/ConfigMaps in the same namespace
- **PrometheusRule** — defines the alerting rules that generate the alerts which AlertmanagerConfig routes
- **Alertmanager CR** — the cluster-level Alertmanager resource that AlertmanagerConfig feeds into as a first-level route

## Exam-Relevant Points

- AlertmanagerConfig is **namespace-scoped** — it only applies to alerts with a matching `namespace` label; this is enforced by the operator, not optional
- The API version is `v1beta1` — not yet stable/v1
- `spec` is the only **required** top-level field; within receivers, `name` is required and must be unique
- Secrets referenced by AlertmanagerConfig **must be in the same namespace** as the AlertmanagerConfig object
- **MS Teams** integration requires Alertmanager >= 0.26.0; **negative match operators** (`!=`, `!~`) require >= 0.22.0
- **BasicAuth takes precedence** over Authorization if both are defined (they are mutually exclusive by design)
- The route defined in AlertmanagerConfig is added as a **first-level route** in the generated Alertmanager configuration
- **Inhibit rules** require understanding of source/target matching: when source alerts match, target alerts with the same `equal` label values are suppressed
- Receiver `name` field is **required** and must be unique across all receivers in the list

