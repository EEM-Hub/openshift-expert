---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/json-flows-format-reference
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-jso.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:36

## Overview
This page documents the network flows format specification used by OpenShift's Network Observability operator. The format defines the schema for network flow records used internally (Loki store), for Kafka export, for Prometheus metrics labels, and for OpenTelemetry integration. Each field includes metadata about its suitability as a Prometheus label (cardinality) and whether it serves as a Loki stream selector label.

## Key Concepts
- **Network flows** are structured records capturing network traffic metadata between sources and destinations in an OpenShift cluster
- **Loki labels** — only a subset of fields are Loki labels (used in stream selectors for log queries): `DstK8S_Namespace`, `DstK8S_OwnerName`, `DstK8S_Type`, `DstK8S_Zone`, `FlowDirection`, `K8S_ClusterName`, `K8S_FlowLayer`, `SrcK8S_Namespace`, `SrcK8S_OwnerName`, `SrcK8S_Type`, `SrcK8S_Zone`, `_RecordType`
- **Cardinality** ratings for Prometheus labels: **fine** (safe to use), **careful** (may increase cardinality), **avoid** (too high cardinality for metrics)
- **Filter IDs** are used with `spec.consolePlugin.quickFilters` in the `FlowCollector` CR
- **FlowDirection** values: 0=Ingress, 1=Egress, 2=Inner (same source and destination node)
- **K8S_FlowLayer** distinguishes `app` vs `infra` traffic
- **_RecordType** values: `flowLog` (regular), `newConnection`, `heartbeat`, `endConnection` (conversation tracking)
- **DNS enrichment fields**: DnsName, DnsLatencyMs, DnsFlagsResponseCode, DnsErrno, DnsId, DnsFlags
- **Packet drop fields**: PktDropBytes, PktDropPackets, PktDropLatestDropCause, PktDropLatestState, PktDropLatestFlags
- **NetworkEvents** captures network policy actions with nested fields: Feature, Type, Namespace, Name, Action, Direction
- **IPSecStatus** tracks IPsec encryption/decryption status via kernel xfrm functions
- **TCP flags** follow RFC-9293 with custom combined flags: SYN_ACK, FIN_ACK, RST_ACK
- **Xlat fields** (XlatDstAddr, XlatSrcAddr, etc.) handle packet translation (NAT) addresses and ports

## Commands and Syntax
- Querying Loki directly requires using **stream selectors** for label fields:
  ```
  {DstK8S_Namespace="my-namespace", FlowDirection="0"}
  ```
- Quick Filters are configured in the FlowCollector CR:
  ```yaml
  spec:
    consolePlugin:
      quickFilters:
        - name: "my-filter"
          filter:
            dst_namespace: "my-namespace"
            protocol: "6"
  ```
- The `FlowMetrics` API allows using flow fields as Prometheus labels (respecting cardinality guidance)

## Relationships
- **FlowCollector CR** — the `spec.consolePlugin.quickFilters` uses Filter IDs from this schema
- **Kafka** — this format is the export schema when Kafka exporter is configured in Network Observability
- **Loki** — the storage backend uses this format; label fields affect query performance
- **Prometheus / FlowMetrics API** — cardinality ratings guide which fields are safe as metric labels
- **OpenTelemetry** — most fields have OTel equivalents, enabling integration with OTel collectors
- **Network policies** — the `NetworkEvents` field captures AdminNetworkPolicy and other policy actions
- **eBPF agent** — the underlying collector that generates these flow records (DNS tracking via eBPF hooks)
- **Conversation tracking** — `_HashId` and `_RecordType` support connection lifecycle tracking

## Exam-Relevant Points
- FlowDirection has three values: 0 (Ingress), 1 (Egress), 2 (Inner) — "Inner" means same source and destination node
- Loki label fields are the only ones usable in stream selectors; non-label fields require filter expressions
- High-cardinality fields (IP addresses, MACs, byte counts, timestamps) should be **avoided** as Prometheus labels
- DNS latency is measured as time between DNS request and response in milliseconds
- Network flow data can be exported to Kafka, stored in Loki, and used for Prometheus metrics
- The `K8S_FlowLayer` field categorizes traffic as either `app` or `infra`
- TCP Round Trip Time (`TimeFlowRttNs`) is the Smoothed RTT (SRTT) measured in nanoseconds
- `NetworkEvents` captures network policy enforcement including the action taken (allow/drop) and direction

