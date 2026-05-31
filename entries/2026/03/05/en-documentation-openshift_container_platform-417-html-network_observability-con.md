---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/configuring-network-observability-operators
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-con.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:34

## Overview
This page covers the configuration of the Network Observability Operator in OpenShift Container Platform 4.17 via the `FlowCollector` custom resource. It details how to view and modify the resource, configure Kafka-based deployment models, export enriched flow data to external systems (Kafka, IPFIX, OpenTelemetry), filter flows at ingestion, set up quick filters for the web console, and tune resource/performance settings for clusters of varying sizes.

## Key Concepts
- **FlowCollector** is the single cluster-wide custom resource (API group `flows.netobserv.io/v1beta2`) that controls all Network Observability configuration; it must be named `cluster`
- **eBPF agent** (`spec.agent.type: eBPF`) is the only supported agent type for flow collection in OpenShift
- **Sampling** (`spec.agent.ebpf.sampling`): default is `50` (1-in-50 chance a flow is captured); `0` or `1` means all flows are sampled; lower values = more resource usage
- **Deployment models**: `Service` (direct, default) or `Kafka` (high-throughput/low-latency); set via `spec.deploymentModel`
- **Loki modes**: `LokiStack` (auto-configures URLs, TLS, tenantID, auth) or `Manual`
- **Running without Loki** saves 20–65% memory and 10–30% CPU by relying on Prometheus only
- **Conversation tracking** is configured under `spec.processor.advanced`; `logTypes` options: `Flows`, `Conversations`, `EndedConversations`, `ALL` (storage: ALL highest, EndedConversations lowest)
- **Two levels of ingestion filters**: eBPF agent filters (earliest stage, best performance) and flowlogs-pipeline filters (later stage, greater control, query-language based)
- **Flowlogs-pipeline filter query language** supports: `AND`, `OR`, `=`, `!=`, `=~`, `!~`, `<`, `<=`, `>`, `>=`, `with(field)`, `without(field)`
- **Quick filters** in the console use source (`src_`), destination (`dst_`), and universal filter keys; `!` suffix on key = negation; double-quotes = exact match
- **Exporters** (`spec.exporters`): can export enriched flows to Kafka, IPFIX, and/or OpenTelemetry simultaneously
- **OpenTelemetry export** supports gRPC and HTTP protocols, can export both logs and metrics, and auto-renames fields to OTel-compliant format (customizable via `fieldsMapping`)

## Commands and Syntax

**Patch FlowCollector sampling via CLI:**
```shell
oc patch flowcollector cluster --type=json \
  -p "[{\"op\": \"replace\", \"path\": \"/spec/agent/ebpf/sampling\", \"value\": <new_value>}]" \
  -n netobserv
```

**Kafka deployment model configuration:**
```yaml
spec:
  deploymentModel: Kafka
  kafka:
    address: "kafka-cluster-kafka-bootstrap.netobserv"
    topic: network-flows
    tls:
      enable: false
```

**Flowlogs-pipeline filter example:**
```yaml
spec:
  processor:
    filters:
      - query: |
          (SrcK8S_Namespace="netobserv" OR (SrcK8S_Namespace="openshift-ingress" AND DstK8S_Namespace="netobserv"))
        outputTarget: Loki
        sampling: 10
```

**OpenTelemetry exporter example:**
```yaml
spec:
  exporters:
  - type: OpenTelemetry
    openTelemetry:
      targetHost: my-otelcol-collector-headless.otlp.svc
      targetPort: 4317
      type: grpc
      logs:
        enable: true
      metrics:
        enable: true
        prefix: netobserv
        pushTimeInterval: 20s
        expiryTime: 2m
```

## Relationships
- **Loki Operator**: LokiStack mode auto-configures Loki integration; LokiStack sizing (1x.extra-small, 1x.small, 1x.medium) maps to cluster size
- **AMQ Streams (Kafka)**: required for Kafka deployment model; topic and TLS must be pre-configured
- **Prometheus**: alternative to Loki for metrics-only observability with lower resource usage; also receives OTel-exported metrics
- **OpenTelemetry Collector**: external sink for logs/metrics via gRPC or HTTP
- **IPFIX collectors**: Splunk, Elasticsearch, Fluentd can consume exported IPFIX flows
- **eBPF flow filtering** connects to the traffic observation features described in "Observing the network traffic"
- **Console plugin** (`spec.consolePlugin`) integrates quick filters and port naming into the OCP web console

## Exam-Relevant Points
- The FlowCollector resource **must be named `cluster`** and only one instance is allowed per cluster
- **eBPF is the only supported agent type** — `spec.agent.type` must be `EBPF`
- Default eBPF sampling is **50** (1-in-50); value of 0 or 1 = capture all flows
- Two deployment models: **Service** (default) and **Kafka**
- Kafka TLS certs must be available in **both** `netobserv` (processor) and `netobserv-privileged` (eBPF agents) namespaces
- Exporters support **Kafka, IPFIX, and OpenTelemetry** — can run simultaneously
- Flowlogs-pipeline filters support a SQL-like query language with boolean and comparison operators
- Quick filter negation uses `!` appended to the key name (e.g., `src_namespace!`)
- **Without Loki**: 20–65% memory savings, 10–30% CPU savings
- Resource scaling guidelines: 250-node cluster needs **1600Mi** eBPF agent memory (vs 800Mi default), **18 processor replicas**, and **Kafka with 48 partitions**
- `spec.agent.ebpf.excludeInterfaces` can reduce observed traffic; `lo` is excluded by default
- `cacheMaxFlows` and `cacheActiveTimeout` tune agent-to-processor traffic volume vs. latency tradeoff

