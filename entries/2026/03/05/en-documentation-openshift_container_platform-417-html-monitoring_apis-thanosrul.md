---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/thanosruler-monitoring-coreos-com-v1
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-thanosrul.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:21

## Overview
The ThanosRuler custom resource (`monitoring.coreos.com/v1`) defines a ThanosRuler deployment in OpenShift Container Platform 4.17. ThanosRuler is a component of the Thanos monitoring stack that evaluates Prometheus recording and alerting rules, connecting to Thanos Querier endpoints for metrics data and forwarding alerts to Alertmanager instances. It is managed by the Prometheus Operator.

## Key Concepts
- **ThanosRuler** is a Kubernetes custom resource of type `object` with a required `spec` field
- Deploys as a **StatefulSet** (evidenced by storage specs, volume mounts, and `minReadySeconds` referencing StatefulSetMinReadySeconds feature gate)
- The default replica label `thanos_ruler_replica` is always added and automatically dropped from alerts
- Default data **retention** is `24h`, configurable with regex pattern `[0-9]+(ms|s|m|h|d|w|y)`
- Default port name is `web`
- Two container names in the pod: `thanos-ruler` and `config-reloader`
- Reserved pod labels/annotations cannot be overridden: `app.kubernetes.io/name`, `app.kubernetes.io/managed-by`, `app.kubernetes.io/instance`, `thanos-ruler`, and the `kubectl.kubernetes.io/default-container` annotation
- **alertmanagersConfig** (Thanos v0.10.0+) supersedes the older `alertmanagersUrl` field
- **queryConfig** (Thanos v0.11.0+) supersedes the older `queryEndpoints` field
- `enforcedNamespaceLabel` forces a namespace-of-origin label on all user-created alerts and metrics
- `prometheusRulesExcludedFromEnforce` is **deprecated** — use `excludedFromEnforcement` instead
- Supports **pausing** deployments — when paused, no actions except deletion are performed
- `additionalArgs` allows passing extra CLI flags but may cause reconciliation failures if conflicting

## Commands and Syntax
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ThanosRuler
metadata:
  name: example-thanos-ruler
spec:
  replicas: 2
  image: quay.io/thanos/thanos:v0.30.0
  queryEndpoints:
    - dnssrv+_http._tcp.thanos-querier.monitoring.svc
  alertmanagersUrl:
    - http://alertmanager.monitoring.svc:9093
  ruleSelector:
    matchLabels:
      role: alert-rules
  ruleNamespaceSelector: {}
  retention: "48h"
  evaluationInterval: "30s"
  storage:
    volumeClaimTemplate:
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
  serviceAccountName: thanos-ruler
  logLevel: info
  logFormat: logfmt
```

Key CLI argument mappings:
- `alertQueryUrl` → `--alert.query-url`
- `alertmanagersConfig` → `--alertmanagers.config`
- `alertmanagersUrl` → `--alertmanagers.url`
- `queryConfig` → `--query.config`
- `grpcServerTlsConfig` → `--grpc-server-tls-*`

## Relationships
- **Prometheus Operator**: Manages the ThanosRuler lifecycle and reconciliation
- **PrometheusRule**: ThanosRuler selects PrometheusRule objects via `ruleSelector` and `ruleNamespaceSelector` for alerting/recording rules
- **Thanos Querier**: ThanosRuler queries metrics from Thanos Querier via `queryEndpoints` or `queryConfig`; Querier also reads recorded rule data from ThanosRuler's gRPC server
- **Alertmanager**: Alerts are forwarded via `alertmanagersUrl` or `alertmanagersConfig`
- **Object Storage**: Optional integration via `objectStorageConfig` for long-term rule data
- **Tracing**: Optional tracing configuration via `tracingConfig` (experimental)
- Shares scheduling primitives (affinity, tolerations, topologySpreadConstraints, nodeSelector) with standard Kubernetes pod specs

## Exam-Relevant Points
- ThanosRuler is part of `monitoring.coreos.com/v1` API group — same group as Prometheus, Alertmanager, ServiceMonitor
- The `spec` field is the **only required** field
- `alertmanagersConfig` requires Thanos **v0.10.0+**; `queryConfig` requires **v0.11.0+**
- The `thanos_ruler_replica` label is **always** added and **always** dropped from alerts
- `ruleNamespaceSelector`: if unspecified, only the ThanosRuler's own namespace is used for rule discovery
- `prometheusRulesExcludedFromEnforce` is deprecated in favor of `excludedFromEnforcement`
- Default retention is **24h**
- gRPC server TLS config currently only supports **CAFile, CertFile, and KeyFile**
- Tracing support is explicitly marked as **experimental** and may have breaking changes
- `listenLocal` makes ThanosRuler bind to loopback only (not the Pod IP)

