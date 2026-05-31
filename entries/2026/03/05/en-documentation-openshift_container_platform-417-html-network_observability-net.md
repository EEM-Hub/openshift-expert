---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/network-observability-cli
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-net.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:37

Here's the structured summary:

---

## Overview
The Network Observability CLI (`oc netobserv`) is a lightweight `oc` plugin for real-time network debugging and troubleshooting in OpenShift. It uses eBPF agents to stream flow and packet data to an ephemeral collector pod, requiring no persistent storage. It is installed separately from the Network Observability Operator and provides instant, live insight into network flows, packets, and metrics.

## Key Concepts
- **Separate from the Operator**: Installed independently; even if the Operator is installed, the CLI must be installed separately
- **eBPF-based**: Relies on eBPF agents deployed as a DaemonSet to collect data
- **Ephemeral collection**: No persistent storage needed; data transferred to local machine after run
- **Short duration only**: Captures should run **8–10 minutes maximum**; longer runs make cleanup difficult
- **Three capture modes**: `flows`, `packets`, and `metrics`
- **Output formats**:
  - Flows: JSON + SQLite database (`./output/flow/`)
  - Packets: PCAP file (`./output/pcap/`, openable with Wireshark)
  - Metrics: Prometheus dashboard via service monitor
- **Live filtering**: Interactive terminal filters by zone, resource, host, owner (PageUp/PageDown to toggle)
- **Feature flags**: Optional eBPF features — DNS tracking, RTT, packet drops, IPsec, network events, UDN mapping, packet translation
- **Krew**: Can optionally be installed via Krew plugin manager

## Commands and Syntax

**Installation:**
```bash
podman login registry.redhat.io
podman create --name netobserv-cli registry.redhat.io/network-observability/network-observability-cli-rhel9:1.11
podman cp netobserv-cli:/oc-netobserv .
podman rm netobserv-cli
sudo mv oc-netobserv /usr/local/bin/
oc netobserv version   # verify
```

**Basic commands:** `flows`, `packets`, `metrics`, `follow`, `stop`, `copy`, `cleanup`, `version`, `help`

**Flow capture with features:**
```bash
oc netobserv flows --enable_pkt_drop --enable_rtt --action=Accept --cidr=0.0.0.0/0 --protocol=TCP --port=49051
```

**Packet capture:**
```bash
oc netobserv packets --action=Accept --cidr=0.0.0.0/0 --protocol=TCP --port=49051
```

**Metrics capture:**
```bash
oc netobserv metrics --enable_pkt_drop --protocol=TCP
```

**Query captured flows with SQLite:**
```sql
SELECT DnsLatencyMs, DnsFlagsResponseCode, DstAddr, DstPort, SrcAddr, SrcPort, Bytes, Packets FROM flow WHERE DnsLatencyMs >10 LIMIT 10;
```

**Cleanup:** `oc netobserv cleanup`

## Relationships
- **Network Observability Operator**: CLI provides a lightweight subset of Operator features without full installation
- **eBPF**: Underlying technology for on-node flow/packet capture
- **Prometheus**: Metrics mode creates a service monitor for on-demand dashboards
- **Wireshark**: PCAP output from packet capture is Wireshark-compatible
- **OpenShift CLI (`oc`)**: The CLI is an `oc` plugin requiring `oc` to be installed
- **Krew / CLI Manager Operator**: Alternative installation methods

## Exam-Relevant Points
- CLI is installed **separately** from the Network Observability Operator — they are independent
- Prerequisites: `oc` CLI, macOS or Linux, `docker` or `podman`
- Captures should be **short duration** (8–10 minutes max)
- Feature options (`--enable_pkt_drop`, `--enable_rtt`, `--enable_dns`, etc.) work with `flows` and `metrics` but **NOT** with `packets`
- Default max capture time: **5 minutes** for flows/packets, **1 hour** for metrics
- Default max capture bytes: **50MB**
- Flow output: JSON + SQLite DB. Packet output: PCAP. Metrics: Prometheus dashboard
- `oc netobserv cleanup` removes all CLI components; runs automatically after capture but may need manual run on connectivity issues
- Default excluded interface: `lo` (loopback)
- Default sampling interval: `1` (every packet)
- Default metrics: `namespace_flows_total`, `node_ingress_bytes_total`, `node_egress_bytes_total`, `workload_ingress_bytes_total`

