---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/installing-troubleshooting
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-ins.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:35

## Overview
This page covers troubleshooting procedures for the Network Observability Operator in OpenShift Container Platform 4.17. It addresses common issues including must-gather diagnostics, missing console menu entries, Kafka connectivity, eBPF interface configuration, memory limits, Loki query errors, rate limiting, and empty ring errors.

## Key Concepts
- **Network Observability Operator** runs in the `netobserv` namespace and consists of multiple components: console plugin, flowlogs-pipeline, eBPF agent, and Loki integration
- **FlowCollector** (`flowcollector.flows.netobserv.io/v1alpha1`) is the central custom resource; its `name` is always `cluster`
- **eBPF agent** operates at OSI layers 3-4 (IP/TCP) — it cannot capture traffic when restricted to layer-2 bridge interfaces (`br-int`, `br-ex`)
- **Loki** is the log storage backend; the **LokiStack** CR controls its configuration including rate limits
- **Prometheus** is preferred over Loki for large time-range queries and is automatically favored by the console when queries are compatible
- **Loki tenant** for network observability uses `X-Scope-OrgID: network`
- Default `perStreamRateLimit` is 3 MB/sec; default `perStreamRateLimitBurst` is 15
- Red Hat Loki Operator sets max message size to **100 MiB**; `spec.loki.batchSize` must not exceed **98 MiB**
- **FlowMetrics API** allows creating custom Prometheus metrics from flow data when built-in metrics are insufficient

## Commands and Syntax

**Must-gather for Network Observability:**
```bash
oc adm must-gather \
  --image-stream=openshift/must-gather \
  --image=quay.io/netobserv/must-gather
```

**Check FlowCollector config:**
```bash
oc -n netobserv get flowcollector cluster -o yaml
```

**Register console plugin manually:**
```bash
oc edit console.operator.openshift.io cluster
# Add under spec.plugins: - netobserv-plugin
```

**Restart console pods:**
```bash
oc delete pods -n openshift-console -l app=console
```

**Check/restart network observability plugin pods:**
```bash
oc get pods -n netobserv -l app=netobserv-plugin
oc logs -n netobserv -l app=netobserv-plugin
```

**Restart flow-pipeline pods (Kafka fix):**
```bash
oc delete pods -n netobserv -l app=flowlogs-pipeline-transformer
```

**Edit Operator Subscription for memory limits:**
```bash
oc edit subscription netobserv-operator -n openshift-netobserv-operator
```
```yaml
spec:
  config:
    resources:
      limits:
        memory: 800Mi
      requests:
        cpu: 100m
        memory: 100Mi
```

**Query Loki labels directly:**
```bash
oc exec deployment/netobserv-plugin -n netobserv -- curl -G -s \
  -H 'X-Scope-OrgID:network' \
  -H 'Authorization: Bearer <api_token>' \
  -k https://loki-gateway-http.netobserv.svc:8080/api/logs/v1/network/loki/api/v1/labels | jq
```

**Query Loki flows by source namespace:**
```bash
oc exec deployment/netobserv-plugin -n netobserv -- curl -G -s \
  -H 'X-Scope-OrgID:network' \
  -H 'Authorization: Bearer <api_token>' \
  -k https://loki-gateway-http.netobserv.svc:8080/api/logs/v1/network/loki/api/v1/query \
  --data-urlencode 'query={SrcK8S_Namespace="my-namespace"}' | jq
```

**LokiStack rate limit tuning:**
```yaml
apiVersion: loki.grafana.com/v1
kind: LokiStack
metadata:
  name: loki
  namespace: netobserv
spec:
  limits:
    global:
      ingestion:
        perStreamRateLimit: 6        # default 3
        perStreamRateLimitBurst: 30  # default 15
  tenants:
    mode: openshift-network
```

## Relationships
- **Loki Operator** — LokiStack must be healthy for flows to be stored and displayed; rate limits and message sizes are configured there
- **OLM / Subscriptions** — memory limits for the operator controller manager are set in the Subscription object, not the FlowCollector
- **Console Operator** — the `netobserv-plugin` must be registered in both the FlowCollector and `console.operator.openshift.io` for the Observe menu entry
- **Kafka** — when using `deploymentModel: KAFKA`, deployment order matters; Kafka must be available before flow-pipeline pods start
- **Prometheus vs Loki** — the console auto-selects Prometheus for compatible queries; changing filters from Pod/Resource to Owner can force Prometheus compatibility
- **FlowMetrics API** — extends Prometheus metrics when built-in ones are insufficient for custom dashboards

## Exam-Relevant Points
- The must-gather image for Network Observability is `quay.io/netobserv/must-gather`
- The FlowCollector resource is always named `cluster` and lives in the `netobserv` namespace
- Console plugin registration requires **both** `spec.consolePlugin.register: true` in the FlowCollector **and** `netobserv-plugin` in `console.operator.openshift.io`
- eBPF agent cannot capture traffic when restricted to `br-int`/`br-ex` alone (layer-2 devices); it needs layer-3 interfaces like `eth0`
- Operator memory limits are configured via the **Subscription** object's `spec.config.resources`, not the FlowCollector
- Loki rate limit error is HTTP 429; fix by increasing `perStreamRateLimit` and `perStreamRateLimitBurst` in the LokiStack CR
- Loki `ResourceExhausted` error: ensure `spec.loki.batchSize` does not exceed 98 MiB (Loki Operator max is 100 MiB)
- Loki "empty ring" after reinstall: remove old PVCs, then reinstall LokiStack
- Loki "empty ring" after certificate rotation: restart `flowlogs-pipeline` and `console-plugin` pods
- If Kafka is deployed **after** the FlowCollector, manually restart `flowlogs-pipeline-transformer` pods
- For large Loki queries: add indexed field filters, switch to Prometheus, or use FlowMetrics API for custom metrics

