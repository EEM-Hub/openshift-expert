---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/egressrouter-network-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-egressrouter.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:27



## Overview
The EgressRouter is an OpenShift custom resource (`network.operator.openshift.io/v1`) that acts as a bridge between pods and external systems by redirecting egress traffic to remote destinations. When an EgressRouter CR is created, the Cluster Network Operator (CNO) automatically creates and manages a service, an egress pod, and a NetworkAttachmentDefinition (NAD), all sharing the CR's name. It is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts
- **Purpose**: Provides a fixed, known source IP for egress traffic from pods to external systems — useful when external firewalls require whitelisted IPs.
- **Managed resources**: For an EgressRouter named `<name>`, the CNO creates: a Service (`<name>`), a Pod (`<name>`), and a NAD (`<name>`).
- **Mode**: The only currently supported mode is **"Redirect"** (DNAT-based redirection). This is the default.
- **Network interface**: Only **macvlan** is currently supported. Macvlan modes: `Bridge` (default), `Private`, `VEPA`, `Passthru`.
- **Addresses**: A list of IP/CIDR + gateway pairs configured on the pod's secondary interface. The `ip` field is required; `gateway` is optional if it can be auto-determined. Supports IPv4 and IPv6.
- **Redirect rules**: L4 DNAT rules specifying `port`, `protocol` (TCP/UDP/SCTP), `destinationIP`, and optional `targetPort`.
- **FallbackIP**: Catches traffic on ports not covered by explicit redirect rules. If no rules and no fallbackIP, undefined-port connections are rejected.
- **Status conditions**: Types are `Available`, `Progressing`, `Degraded` with standard `status` values (True/False/Unknown).

## Commands and Syntax
**API Group/Version**: `network.operator.openshift.io/v1`

**Example CR structure**:
```yaml
apiVersion: network.operator.openshift.io/v1
kind: EgressRouter
metadata:
  name: my-egress-router
  namespace: my-namespace
spec:
  addresses:
    - ip: "192.168.1.100/24"
      gateway: "192.168.1.1"
  mode: Redirect
  networkInterface:
    macvlan:
      mode: Bridge
      master: eth0          # optional if inferable from IP
  redirect:
    fallbackIP: "203.0.113.10"
    redirectRules:
      - port: 8080
        protocol: TCP
        destinationIP: "203.0.113.25"
        targetPort: 80      # optional, defaults to port value
```

**API Endpoints**:
| Endpoint | Verbs |
|----------|-------|
| `/apis/network.operator.openshift.io/v1/egressrouters` | GET (list all) |
| `.../namespaces/{ns}/egressrouters` | GET, POST, DELETE (collection) |
| `.../namespaces/{ns}/egressrouters/{name}` | GET, PUT, PATCH, DELETE |
| `.../namespaces/{ns}/egressrouters/{name}/status` | GET, PUT, PATCH |

## Relationships
- **Cluster Network Operator (CNO)**: Consumes the EgressRouter CR and reconciles the managed resources.
- **NetworkAttachmentDefinition (NAD)**: Auto-created by CNO; uses Multus to attach a macvlan secondary interface to the egress pod.
- **Macvlan / Multus CNI**: The underlying network mechanism; requires a host interface (master) capable of macvlan.
- **EgressNetworkPolicy / EgressFirewall**: Complementary features — EgressRouter gives a fixed source IP, while egress policies control which destinations pods can reach.
- **Services**: The auto-created Service allows other pods to send traffic to the egress router pod.

## Exam-Relevant Points
- The **only supported mode** is `Redirect`; the **only supported interface type** is `macvlan`.
- Creating an EgressRouter CR automatically creates **three resources**: a Service, a Pod, and a NAD — all named after the CR.
- The `addresses[].ip` field is **required**; `gateway` is optional.
- Redirect rules require `destinationIP`, `port`, and `protocol`; `targetPort` is optional (defaults to `port`).
- Supported protocols for redirect rules: **TCP, UDP, SCTP**.
- Macvlan default mode is **Bridge**; the `master` interface is optional if inferable.
- If redirect rules exist but no `fallbackIP` is set, connections on undefined ports are **rejected**.
- The API group is `network.operator.openshift.io/v1` — this is an **operator-managed** resource, not a core Kubernetes resource.

