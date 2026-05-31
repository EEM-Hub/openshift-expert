---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/metrics-dashboards-alerts
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-met.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:36

## Overview
This page covers how the Network Observability Operator uses the `flowlogs-pipeline` component to generate Prometheus metrics from network flow logs in OpenShift Container Platform 4.17. It details viewing built-in dashboards, the full list of available metrics, creating custom alerts via `AlertingRule` resources, defining custom metrics via the `FlowMetric` API, building custom dashboard charts, and detecting SYN flood attacks using TCP flags.

## Key Concepts
- **flowlogs-pipeline** generates metrics from flow logs; all metrics are prefixed with `netobserv_` in Prometheus
- **Two built-in dashboards**: `Netobserv` (traffic metrics) and `Netobserv/Health` (operator health)
- **Metrics are configurable** via `spec.processor.metrics.includeList` in the `FlowCollector` custom resource
- **FlowMetric API** (`flows.netobserv.io/v1alpha1`) enables custom Prometheus metrics from flow log fields
- **FlowMetric types**: `Counter` (bytes/packets counting), `Histogram` (latency values like RTT)
- **FlowMetric must be created** in the namespace defined in `FlowCollector` `spec.namespace` (default: `netobserv`)
- **`$METRIC` variable** is used in PromQL within FlowMetric chart definitions to reference the metric name
- **High cardinality warning**: Labels like `SrcK8S_Name` produce high cardinality and can affect Prometheus memory
- **Infrastructure vs Application** metrics are shown in split-view for namespace and workloads
- **NetworkEvents** is Technology Preview only (available in OCP 4.17 and 4.18)

## Commands and Syntax

**Viewing dashboards**: Observe → Dashboards → select `Netobserv` or `Netobserv/Health`

**Default-enabled metrics** (marked with `*`):
- `namespace_flows_total`, `node_ingress_bytes_total`, `workload_ingress_bytes_total`
- `namespace_drop_packets_total` (requires PacketDrop feature + privileged mode)
- `namespace_dns_latency_seconds` (requires DNSTracking feature)
- `namespace_rtt_seconds` (requires FlowRTT feature)
- `namespace_network_policy_events_total` (requires NetworkEvents feature)

**Creating an AlertingRule for high bandwidth**:
```yaml
apiVersion: monitoring.openshift.io/v1
kind: AlertingRule
metadata:
  name: netobserv-alerts
  namespace: openshift-monitoring
spec:
  groups:
  - name: NetObservAlerts
    rules:
    - alert: NetObservIncomingBandwidth
      expr: sum(rate(netobserv_workload_ingress_bytes_total{SrcK8S_Namespace="openshift-ingress"}[1m])) by (job, DstK8S_Namespace, DstK8S_OwnerName, DstK8S_OwnerType) > 10000000
      for: 30s
      labels:
        severity: warning
```

**Creating a FlowMetric (Counter for external ingress)**:
```yaml
apiVersion: flows.netobserv.io/v1alpha1
kind: FlowMetric
metadata:
  name: flowmetric-cluster-external-ingress-traffic
  namespace: netobserv
spec:
  metricName: cluster_external_ingress_bytes_total
  type: Counter
  valueField: Bytes
  direction: Ingress
  labels: [DstK8S_HostName,DstK8S_Namespace,DstK8S_OwnerName,DstK8S_OwnerType]
  filters:
  - field: SrcSubnetLabel
    matchType: Absence
```

**Creating a FlowMetric (Histogram for RTT)**:
```yaml
spec:
  metricName: cluster_external_ingress_rtt_seconds
  type: Histogram
  valueField: TimeFlowRttNs
  divider: "1000000000"    # convert nanos to seconds
  buckets: [".001", ".005", ".01", ".02", ".03", ".04", ".05", ".075", ".1", ".25", "1"]
```

**SYN flood detection** uses `Flags="2"` (SYN-only) with threshold `> 300` flows/minute.

**Nested field metrics** use `>` notation: `NetworkEvents>Type`, `NetworkEvents>Namespace`, with optional `flatten` and `remap` fields.

**Custom charts** are defined in FlowMetric `spec.charts[]` with properties: `dashboardName`, `sectionName`, `title`, `unit`, `type` (SingleStat/StackArea/Line), and `queries[].promQL`.

## Relationships
- **FlowCollector CR** controls which metrics are generated (`spec.processor.metrics.includeList`) and enables features (`spec.agent.ebpf.features`: PacketDrop, DNSTracking, FlowRTT, NetworkEvents)
- **Prometheus** stores and queries all netobserv metrics; accessed via Observe → Metrics
- **AlertingRule** resources go in `openshift-monitoring` namespace and use standard Prometheus alerting
- **eBPF agent** features (PacketDrop requires `privileged` mode) gate availability of drop/DNS/RTT/event metrics
- **Subnet labels** (`spec.processor.subnetLabels`) enable filtering by `SrcSubnetLabel`/`DstSubnetLabel`
- Connects to OCP monitoring stack, Prometheus dashboards, and Network Observability Operator installation

## Exam-Relevant Points
- All Network Observability metrics are prefixed with `netobserv_` in Prometheus
- Default metrics: `namespace_flows_total`, `node_ingress_bytes_total`, `workload_ingress_bytes_total`
- Metrics are configured in `spec.processor.metrics.includeList` of the `FlowCollector` CR
- PacketDrop metrics require `privileged` mode enabled in `spec.agent.ebpf.features`
- AlertingRule resources must be created in the `openshift-monitoring` namespace
- FlowMetric resources must be created in the `netobserv` namespace (or the namespace defined in FlowCollector)
- FlowMetric `direction` field should be specified to avoid duplicate counting (both ingress and egress captured by default)
- RTT is provided in nanoseconds; use `divider: "1000000000"` to convert to seconds for Prometheus
- TCP flag value `2` represents SYN-only packets (used for SYN flood detection)
- Custom dashboards created via FlowMetric are prefixed with `Netobserv /`
- NetworkEvents is Technology Preview — not supported for production use

