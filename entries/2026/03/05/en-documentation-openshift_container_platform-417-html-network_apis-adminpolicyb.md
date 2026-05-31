---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/adminpolicybasedexternalroute-k8s-ovn-org-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-adminpolicyb.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:25



## Overview

AdminPolicyBasedExternalRoute is a cluster-scoped CRD in the `k8s.ovn.org/v1` API group that allows cluster administrators to define policies for routing egress traffic from pods in selected namespaces through specified external gateway IPs. It is part of the OVN-Kubernetes network plugin and provides a declarative way to configure external routing for egress traffic leaving the cluster.

## Key Concepts

- **Cluster-admin only resource** — allows administrators to control egress routing policies across namespaces
- **Namespace targeting** — uses `spec.from.namespaceSelector` with standard label selectors (`matchLabels`, `matchExpressions`) to determine which namespaces are affected
- **Two types of next hops:**
  - **Static hops** — fixed external gateway IPs (IPv4 or IPv6); requires `ip` field
  - **Dynamic hops** — gateway IPs derived from pods running inside the cluster; requires both `podSelector` and `namespaceSelector`
- **Dynamic hop details:**
  - `networkAttachmentName` — specifies a Multus network name to retrieve the gateway IP; when empty, assumes the pod uses HostNetwork and the node's IP is used
  - `podSelector` — selects which pods serve as external gateways
  - `namespaceSelector` — filters namespaces where gateway pods reside
- **BFD support** — both static and dynamic hops support `bfdEnabled` (Bidirectional Forwarding Detection), defaults to `false`
- **Status fields** — `lastTransitionTime`, `messages` (human-readable), and `status` (success indication)

## Commands and Syntax

**API Group/Version:** `k8s.ovn.org/v1`

**API Endpoints:**
- `GET/POST/DELETE /apis/k8s.ovn.org/v1/adminpolicybasedexternalroutes` — list, create, delete collection
- `GET/PUT/PATCH/DELETE /apis/k8s.ovn.org/v1/adminpolicybasedexternalroutes/{name}` — CRUD on specific resource
- `GET/PUT/PATCH /apis/k8s.ovn.org/v1/adminpolicybasedexternalroutes/{name}/status` — status subresource

**Example structure:**
```yaml
apiVersion: k8s.ovn.org/v1
kind: AdminPolicyBasedExternalRoute
metadata:
  name: example-route
spec:
  from:
    namespaceSelector:
      matchLabels:
        env: production
  nextHops:
    static:
      - ip: "192.168.1.1"
        bfdEnabled: false
    dynamic:
      - podSelector:
          matchLabels:
            app: gateway
        namespaceSelector:
          matchLabels:
            purpose: egress
        networkAttachmentName: "gateway-net"
        bfdEnabled: true
```

## Relationships

- **OVN-Kubernetes** — this CRD is specific to OVN-Kubernetes CNI plugin (`k8s.ovn.org` API group)
- **Multus CNI** — dynamic hops can reference Multus network attachments via `networkAttachmentName`
- **Egress routing** — complements other egress mechanisms (EgressIP, EgressFirewall, EgressRouter)
- **Namespace selectors** — uses the same label selector pattern as NetworkPolicy and other namespace-scoped policies
- **BFD protocol** — integrates with Bidirectional Forwarding Detection for faster link failure detection on gateway paths

## Exam-Relevant Points

- This is a **cluster-scoped** resource (no namespace in the path), managed by **cluster admins only**
- Required spec fields: `from` (with `namespaceSelector`) and `nextHops`
- Dynamic hops require **both** `podSelector` and `namespaceSelector`; static hops require only `ip`
- When `networkAttachmentName` is empty on a dynamic hop, the system assumes **HostNetwork** and uses the **node IP**
- BFD defaults to **false** on both hop types
- The resource is part of `k8s.ovn.org/v1` — only available with **OVN-Kubernetes** network plugin
- Label selector operators: `In`, `NotIn`, `Exists`, `DoesNotExist`
- This controls **egress** traffic routing to destinations **outside the cluster**

