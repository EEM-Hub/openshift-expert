---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/podmonitor-monitoring-coreos-com-v1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-podmonito.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:19



## Overview

The PodMonitor is a Custom Resource (CRD) from the `monitoring.coreos.com/v1` API group used in OpenShift Container Platform 4.17. It defines how Prometheus should discover and scrape metrics directly from a set of pods, without requiring a Service. The only required field is `.spec.selector`, which uses label selectors to identify target pods.

## Key Concepts

- **PodMonitor vs ServiceMonitor**: PodMonitor targets pods directly; ServiceMonitor targets pods behind Services. Use PodMonitor when pods expose metrics but aren't fronted by a Service.
- **`.spec.selector`** (required): Label selector that identifies which Pod objects Prometheus should scrape.
- **`.spec.namespaceSelector`**: Controls which namespaces to discover pods from. Set `any: true` for all namespaces, or use `matchNames` for specific ones.
- **`.spec.podMetricsEndpoints`**: Array defining the metrics endpoints on matched pods — includes port, path, scheme, interval, auth, TLS, and relabeling config.
- **`jobLabel`**: Selects a pod label to use as the Prometheus `job` label. Defaults to `<namespace>/<name>` of the PodMonitor if empty.
- **`podTargetLabels`**: Transfers specified labels from the Pod object onto ingested metrics.
- **`attachMetadata`**: Adds additional metadata (e.g., node info) to discovered targets. Requires Prometheus >= v2.37.0.
- **`filterRunning`**: Enabled by default; drops pods not in Running phase from target discovery.
- **Authentication options** for scrape endpoints are mutually exclusive: `authorization`, `basicAuth`, or `oauth2` (only one at a time).
- **`bearerTokenSecret`** is deprecated — use `authorization` instead.
- **Relabeling**: Two levels — `relabelings` (applied to target metadata labels before scrape) and `metricRelabelings` (applied to scraped samples before ingestion).
- **Limits**: `sampleLimit`, `targetLimit`, `labelLimit`, `labelNameLengthLimit`, `labelValueLengthLimit`, `keepDroppedTargets`, `bodySizeLimit` — all per-scrape safeguards.

## Commands and Syntax

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: example-pod-monitor
  namespace: my-namespace
spec:
  selector:
    matchLabels:
      app: my-app
  namespaceSelector:
    matchNames:
      - my-namespace
  podMetricsEndpoints:
    - port: metrics
      path: /metrics
      interval: 30s
      scheme: https
      tlsConfig:
        insecureSkipVerify: false
        ca:
          secret:
            key: ca.crt
            name: my-tls-secret
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_label_app]
          targetLabel: app
          action: Replace
      metricRelabelings:
        - sourceLabels: [__name__]
          regex: "expensive_metric_.*"
          action: Drop
```

**Relabeling action values**: `Replace` (default), `Keep`, `Drop`, `HashMod`, `LabelMap`, `LabelDrop`, `LabelKeep`, `Uppercase` (>=v2.36.0), `Lowercase` (>=v2.36.0), `DropEqual` (>=v2.41.0), `KeepEqual` (>=v2.41.0).

## Relationships

- **Prometheus Operator**: PodMonitor is a CRD managed by the Prometheus Operator, which translates it into Prometheus scrape configuration.
- **ServiceMonitor**: Sibling CRD — ServiceMonitor selects Services, PodMonitor selects Pods directly.
- **PrometheusRule**: Defines alerting/recording rules that consume metrics scraped via PodMonitor.
- **Secrets/ConfigMaps**: Auth credentials (basicAuth, OAuth2, TLS certs) are referenced from Kubernetes Secrets and ConfigMaps in the same namespace.
- **OpenShift Monitoring Stack**: PodMonitors integrate with the cluster monitoring operator's Prometheus instances.

## Exam-Relevant Points

- The **only required field** in `.spec` is `selector` — a label selector for pod discovery.
- PodMonitor scrapes **pods directly** (no Service needed), unlike ServiceMonitor.
- Authentication methods (`authorization`, `basicAuth`, `oauth2`) are **mutually exclusive** — cannot combine them on the same endpoint.
- `bearerTokenSecret` is **deprecated**; the replacement is `authorization`.
- `honorLabels: true` preserves the metric's own labels when they collide with target labels.
- Default scrape `path` is `/metrics`; default `scheme` is `http`.
- `filterRunning` is **enabled by default** — non-running pods are excluded from discovery.
- `relabelings` apply to **target labels** (before scrape); `metricRelabelings` apply to **scraped samples** (before ingestion).
- The PodMonitor Secret must be in the **same namespace** as the PodMonitor object.
- `namespaceSelector.any: true` discovers pods across **all namespaces**.

