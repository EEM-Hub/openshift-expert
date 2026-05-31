---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/metallb-operator
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-meta.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:48

## Overview
MetalLB is a load balancer solution for OpenShift Container Platform clusters running on bare metal or infrastructure without a native cloud load balancer. The MetalLB Operator manages the lifecycle of MetalLB, which assigns external IP addresses to `LoadBalancer` type services. It operates in two modes: Layer 2 (using ARP/NDP) and BGP (Border Gateway Protocol), each with distinct traffic distribution and failover characteristics.

## Key Concepts

- **MetalLB purpose**: Provides fault-tolerant external IP access to applications on bare-metal or bare-metal-like infrastructure (vSphere, IBM Z, IBM Power)
- **Two modes of operation**:
  - **Layer 2**: One node announces the service IP via ARP (IPv4) or NDP (IPv6); all traffic flows through that single node; failover uses gratuitous ARP
  - **BGP**: Each speaker pod advertises the load balancer IP to BGP peers; router distributes traffic across nodes; failure detection delegated to the network
- **Two software components**:
  - **Controller**: A deployment (single pod) that allocates IP addresses from address pools to LoadBalancer services
  - **Speaker**: A DaemonSet running on each node (configurable via node selector) that advertises allocated IPs
- **Speaker pods are host-networked** — their IP is identical to the node's host network IP
- **Six custom resources**: `MetalLB`, `IPAddressPool`, `L2Advertisement`, `BGPAdvertisement`, `BGPPeer`, `BFDProfile`
- **Only one MetalLB CR instance** is supported per cluster
- **MetalLB and IP failover are incompatible** — remove IP failover before installing MetalLB
- **External traffic policy**:
  - `cluster` (default): Traffic distributed to all pods; client IP obscured
  - `local`: Traffic only sent to pods on the receiving node; preserves client IP
- **BFD (Bidirectional Forwarding Detection)**: Provides faster link failure detection than BGP alone

## Commands and Syntax

**IPAddressPool formats** (IP range specification):
- Single IP: `1.1.1.1-1.1.1.1`
- CIDR notation: `192.168.100.0/24`
- Range: `192.168.100.1-192.168.100.254`

**Controller log entry for successful IP allocation:**
```
"event":"ipAllocated","ip":"172.22.0.201","msg":"IP address assigned by controller"
```

**Debugging speaker pod issues:**
```bash
oc describe pod -n <namespace>
```

**Key CR fields:**
- `spec.externalTrafficPolicy`: Set to `cluster` or `local` on the Service
- `spec.myASN`: MetalLB's Autonomous System Number (must be the same across all BGPPeer CRs)
- `spec.routerID`: Optional, but must be consistent across all BGPPeer CRs
- `spec.serviceAllocation`: Controls IP assignment to specific services/namespaces in IPAddressPool

**Installation**: Via OperatorHub in the web console (cluster admin required)

## Relationships

- **Replaces IP failover**: MetalLB is preferred over VRRP/keepalived-based IP failover for HA
- **Works with CNI network provider**: Service proxy (from CNI plugin) distributes traffic after it enters the node
- **IPAddressPool ↔ Advertisements**: A single IPAddressPool can be referenced by both L2Advertisement and BGPAdvertisement CRs
- **BGPPeer ↔ BFDProfile**: BFD profiles attach to BGP peers for faster failure detection
- **External traffic policy ↔ BGP ECMP**: Router ECMP group limits can restrict how many nodes actually receive traffic
- **OVN overlay network**: When MetalLB and additional networks share a VLAN, traffic should route via OVN overlay to avoid connection failures

## Exam-Relevant Points

- MetalLB is for **bare metal and infrastructure without native load balancers** (bare metal, vSphere, IBM Z, IBM Power)
- **Layer 2 limitation**: All traffic for a service goes through a **single node** (bandwidth bottleneck); it's technically a **failover mechanism, not a true load balancer**
- **Layer 2 failover**: Uses **gratuitous ARP**; typical failover within **10 seconds**
- **BGP limitation**: All BGP peers must share a **single ASN** (`spec.myASN`) and a **single router ID** — this differs from community MetalLB
- **BGP session termination** (node failure or speaker restart) can **reset all active connections**
- **External traffic policy `local`** preserves client IP but risks uneven distribution; **`cluster`** (default) obscures client IP but distributes evenly
- **ECMP group limit**: If router limit < advertising nodes, some nodes won't receive traffic; prefer `cluster` policy in that case
- **MetalLB and IP failover are incompatible** — must remove IP failover first
- **Do not use the same VLAN** for MetalLB and an additional network interface on the same node — use different subnets
- **Only one MetalLB CR** is supported; deleting it removes MetalLB from the cluster
- Speaker pod that announces the external IP in L2 mode **must be on the same node as a Ready endpoint**

