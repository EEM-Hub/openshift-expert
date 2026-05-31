---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/nw-observe-network-traffic
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-nw-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:38

## Overview
Chapter 10 covers how administrators observe network traffic in the OpenShift Container Platform web console using the Network Observability Operator. It describes three primary views — Overview, Traffic Flows, and Topology — each providing different graphical representations and analysis capabilities for network flow data collected via eBPF agents. The chapter also covers advanced features including packet drop tracking, DNS tracking, Round-Trip Time analysis, eBPF flow rule filtering, conversation tracking, IPsec monitoring, and user-defined network support.

## Key Concepts
- **Network Observability Operator** uses eBPF (extended Berkeley Packet Filter) technology to collect network flow data across the cluster
- **Three main views**: Overview (aggregated metrics), Traffic Flows (granular tabular data), Topology (graphical network graph)
- **Overview scope options**: Node, Namespace, Owner, Zones, Cluster, or Resource (default: Namespace)
- **Packet drop tracking** uses eBPF tracepoint hooks; detects two types:
  - **Host drops** — prefixed with `SKB_DROP` (e.g., `SKB_DROP_REASON_NO_SOCKET`, `SKB_DROP_REASON_TCP_CSUM`)
  - **OVS drops** — prefixed with `OVS_DROP` (e.g., `OVS_DROP_LAST_ACTION` from network policy, `OVS_DROP_IP_TTL`)
- **DNS tracking** supports IPv4/IPv6, UDP and TCP; monitors queries, responses, latencies (avg, 90th/99th percentile)
- **Round-Trip Time (RTT)** uses TCP smoothed RTT (sRTT) from `fentry/tcp_rcv_established` eBPF hookpoint
- **Conversation tracking** groups flows by IP addresses, ports, and protocols into a unique Conversation Id with start/tick/end events
- **eBPF flow rule filter** controls packet capture volume using CIDR notation and port-based rules with Accept/Reject actions
- **User-defined networks (UDN)** provide custom L2/L3 network segments; when `UDNMapping` is enabled, Traffic flows table shows UDN labels
- **OVN-Kubernetes networking events** tracking is Technology Preview — monitors network policies, admin network policies, and egress firewall rules
- **IPsec tracking** adds an IPsec Status column and generates an encryption dashboard
- **Topology view** displays a graphical network graph with configurable layouts (Cola, ColaNoForce, Concentric, Dagre, Force, Grid) and export to PNG

## Commands and Syntax

**Enable IPsec tracking in FlowCollector:**
```yaml
apiVersion: flows.netobserv.io/v1beta2
kind: FlowCollector
metadata:
  name: cluster
spec:
  namespace: netobserv
  agent:
    type: eBPF
    ebpf:
      features:
      - "IPSec"
```

**Configure conversation tracking:**
```yaml
apiVersion: flows.netobserv.io/v1beta2
kind: FlowCollector
metadata:
  name: cluster
spec:
  processor:
    logTypes: Flows              # Options: Flows, All, Conversations, EndedConversations
    advanced:
      conversationEndTimeout: 10s
      conversationHeartbeatInterval: 30s
```

**eBPF flow filter configuration parameters** (in FlowCollector spec):
- `enable`: true/false
- `cidr`: IP/mask (e.g., `0.0.0.0/0` for any IPv4, `::/0` for any IPv6)
- `action`: `Accept` or `Reject`
- `direction`: `Ingress` or `Egress`
- `protocol`: TCP, UDP, SCTP, ICMP, ICMPv6
- `tcpFlags`: SYN, SYN-ACK, ACK, FIN, RST, PSH, URG, ECE, CWR, FIN-ACK, RST-ACK
- `ports`, `sourcePorts`, `destPorts`: single integer or `"start-end"` range
- `peerIP`: specific IP to match

**Navigation paths:**
- **Observe → Network Traffic → Overview** tab
- **Observe → Network Traffic → Traffic flows** tab
- **Observe → Network Traffic → Topology** tab

**Prometheus metric for flow filtering:** `netobserv_agent_filtered_flows_total`

## Relationships
- **eBPF agents** are the data collection layer underpinning all Network Observability features
- **FlowCollector custom resource** is the central configuration object for all features (packet drops, DNS, RTT, IPsec, conversations, flow filters)
- **Loki** is used as the backend data store for flow logs; queries can use LogQL
- **Prometheus/metrics dashboards** — Netobserv/Health dashboard shows eBPF agent statistics
- **Network policies and admin network policies** — OVN-Kubernetes event tracking monitors their enforcement
- **IPsec encryption** — must be enabled at the cluster level before Network Observability can track it
- **User-defined networks** — relates to OVN-Kubernetes CNI and multiple networks configuration
- **Topology view** connects to the same data as Overview and Traffic Flows but provides visual graph representation

## Exam-Relevant Points
- Network traffic observation requires **administrator access**
- The three views are **Overview**, **Traffic Flows**, and **Topology** — accessed under **Observe → Network Traffic**
- Default Overview scope is **Namespace**; options include Node, Namespace, Owner, Zones, Cluster, Resource
- Packet drops are detected as **host drops (SKB_DROP)** and **OVS drops (OVS_DROP)**
- DNS tracking supports **IPv4 and IPv6** over **UDP and TCP**
- RTT uses **TCP smoothed RTT (sRTT)** from the `fentry/tcp_rcv_established` hookpoint
- `logTypes` values control conversation tracking storage: `All` (highest storage), `EndedConversations` (lowest storage)
- Flow filter actions: **Accept** (cache in eBPF table), **Reject** (drop, don't cache); unmatched flows are cached
- Flow filter metrics: `FlowFilterAcceptCounter`, `FlowFilterRejectCounter`, `FlowFilterNoMatchCounter`
- **OVN-Kubernetes networking events** is **Technology Preview** — not for production use
- IPsec feature is enabled by adding `"IPSec"` to `spec.agent.ebpf.features` in FlowCollector
- Topology layout options: **Cola** (default), ColaNoForce, Concentric, Dagre, Force, Grid
- Traffic flows data can be **exported** for external analysis
- The `FlowCollector` resource named **cluster** is the singleton configuration object

