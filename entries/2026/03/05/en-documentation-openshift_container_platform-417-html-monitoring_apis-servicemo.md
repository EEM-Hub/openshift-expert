---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/servicemonitor-monitoring-coreos-com-v1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-servicemo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:20



## Overview

The ServiceMonitor is a Custom Resource Definition (CRD) from the `monitoring.coreos.com/v1` API group used in OpenShift Container Platform to define how Prometheus should discover and scrape metrics from a set of Kubernetes Services. It is the primary mechanism for configuring service-level monitoring targets in the Prometheus Operator-based monitoring stack.

## Key Concepts

- **ServiceMonitor** is of type `object` with one required field: `spec`
- **`spec.selector`** (required) — a label selector that determines which Kubernetes `Endpoints` objects (backing Services) Prometheus will discover as scrape targets
- **`spec.endpoints[]`** — defines the list of endpoints to scrape, including port, path, interval, scheme, authentication, TLS, and relabeling configuration
- **`spec.namespaceSelector`** — controls which namespaces are searched for matching Endpoints objects
- **`spec.jobLabel`** — selects a label from the associated Service to use as the Prometheus `job` label; defaults to the Service name if unset
- **`spec.podTargetLabels`** — transfers labels from the associated Pod onto ingested metrics
- **`spec.targetLabels`** — transfers labels from the associated Service onto ingested metrics
- **`spec.attachMetadata`** — adds extra metadata (e.g., node info) to discovered targets (requires Prometheus >= v2.37.0)
- **Scrape limits**: `sampleLimit`, `targetLimit`, `labelLimit`, `labelNameLengthLimit`, `labelValueLengthLimit`, `bodySizeLimit`, `keepDroppedTargets`
- **Authentication options** per endpoint (mutually exclusive): `authorization`, `basicAuth`, `oauth2`
- **`bearerTokenFile`** and **`bearerTokenSecret`** are deprecated in favor of `authorization`
- **Relabeling**: two levels — `relabelings` (target discovery relabeling) and `metricRelabelings` (applied to samples before ingestion)
- **RelabelConfig actions**: Replace (default), Uppercase, Lowercase (>= v2.36.0), DropEqual, KeepEqual (>= v2.41.0), HashMod
- **TLS configuration** supports CA/cert/key via Secrets or ConfigMaps, plus `insecureSkipVerify` and `serverName`
- **`filterRunning`** — when true (default), drops pods in Failed/Succeeded state from target discovery
- **`scrapeClass`** — assigns a scrape class to the ServiceMonitor
- **`scrapeProtocols`** — defines protocol negotiation order (requires Prometheus >= v2.49.0)

## Commands and Syntax

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: example-monitor
  namespace: my-namespace
spec:
  selector:
    matchLabels:
      app: my-app
  namespaceSelector:
    matchNames:
      - my-namespace
  endpoints:
    - port: metrics          # Service port name
      path: /metrics         # default
      interval: 30s
      scheme: https
      tlsConfig:
        insecureSkipVerify: false
        ca:
          secret:
            key: ca.crt
            name: my-tls-secret
      bearerTokenSecret:       # deprecated — use authorization
        key: token
        name: my-token-secret
      authorization:
        type: Bearer           # default
        credentials:
          key: token
          name: my-secret
      metricRelabelings:
        - sourceLabels: [__name__]
          regex: "expensive_metric_.*"
          action: Drop
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_label_app]
          targetLabel: app
          action: Replace
```

## Relationships

- **Prometheus Operator** watches ServiceMonitor resources and generates Prometheus scrape configuration automatically
- **PodMonitor** is the sibling CRD for monitoring pods directly (without a Service)
- **PrometheusRule** defines alerting/recording rules that consume the metrics scraped via ServiceMonitors
- **Kubernetes Services & Endpoints** — the ServiceMonitor's `selector` matches Service labels; Prometheus then scrapes the backing Endpoints
- **Secrets/ConfigMaps** — authentication credentials (basic auth, OAuth2, bearer tokens) and TLS certificates are referenced from these Kubernetes resources
- **Alertmanager** receives alerts generated from rules operating on ServiceMonitor-scraped metrics

## Exam-Relevant Points

- The only required field under `.spec` is **`selector`** — you must provide a label selector
- **`port`** in endpoints refers to the **Service port name**, not a number; `targetPort` refers to the Pod container port
- `port` takes precedence over `targetPort` when both are specified
- **`authorization`**, **`basicAuth`**, and **`oauth2`** are **mutually exclusive** — only one can be set per endpoint
- `bearerTokenFile` and `bearerTokenSecret` are **deprecated**; use `authorization` instead
- **`metricRelabelings`** apply to samples **before ingestion**; **`relabelings`** apply to **target metadata labels** during discovery
- Default scrape `scheme` is **`http`**; default scrape `path` is **`/metrics`**
- The ServiceMonitor must be in a namespace watched by the Prometheus Operator (or its `serviceMonitorNamespaceSelector` must include the namespace)
- `honorLabels: true` preserves the metric's own labels when they collide with target labels
- `sampleLimit` controls the per-scrape limit on accepted samples — exceeding it causes the scrape to fail
- The `jobLabel` field controls how the Prometheus `job` label is populated from Service labels

