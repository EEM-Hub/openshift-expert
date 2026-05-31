---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/egressfirewall-k8s-ovn-org-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-egressfirewa.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:26



## Overview

The EgressFirewall resource (`k8s.ovn.org/v1`) controls egress traffic from pods in a namespace to destinations outside the OpenShift cluster. It defines ordered rules that allow or deny outbound traffic based on destination (CIDR, DNS name, or node selector) and optional port/protocol filters. If no rule matches or no EgressFirewall exists, traffic is **allowed by default**.

## Key Concepts

- **Namespace-scoped**: Each EgressFirewall applies to a single namespace; pods in that namespace have their egress traffic evaluated against its rules
- **Ordered evaluation**: Rules in the `spec.egress[]` array are evaluated in order; first match wins
- **Default allow**: If no EgressFirewall is present or no rule matches, traffic is allowed
- **Rule types**: Each rule has a `type` of either `Allow` or `Deny`
- **Three destination selectors** (mutually exclusive — only one can be set per rule):
  - `cidrSelector` — match by CIDR range (e.g., `10.0.0.0/8`)
  - `dnsName` — match by domain name; supports single-level wildcards (`*.example.com` matches `sub1.example.com` but NOT `sub2.sub1.example.com`)
  - `nodeSelector` — match by Kubernetes node IP using label selectors (`matchLabels` / `matchExpressions`)
- **Port filtering**: Optional `ports[]` array specifying `port` (integer) and `protocol` (tcp, udp, sctp)
- **Status**: Reports observed status with `status` string and `messages` array
- **API group**: `k8s.ovn.org/v1` (OVN-Kubernetes specific)

## Commands and Syntax

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: my-namespace
spec:
  egress:
  - type: Allow
    to:
      cidrSelector: 1.2.3.0/24
    ports:
    - port: 443
      protocol: tcp
  - type: Allow
    to:
      dnsName: "*.example.com"
  - type: Allow
    to:
      nodeSelector:
        matchLabels:
          node-role.kubernetes.io/worker: ""
  - type: Deny
    to:
      cidrSelector: 0.0.0.0/0
```

**API endpoints:**
- `GET /apis/k8s.ovn.org/v1/egressfirewalls` — list all across namespaces
- `POST /apis/k8s.ovn.org/v1/namespaces/{namespace}/egressfirewalls` — create
- `GET/PUT/PATCH/DELETE /apis/k8s.ovn.org/v1/namespaces/{namespace}/egressfirewalls/{name}` — CRUD on specific resource
- `.../status` sub-resource for status read/update

## Relationships

- **OVN-Kubernetes CNI**: EgressFirewall is an OVN-Kubernetes resource; only available when using the OVN-Kubernetes network plugin
- **NetworkPolicy**: Complements NetworkPolicy — NetworkPolicy controls pod-to-pod traffic, while EgressFirewall controls pod-to-external traffic
- **EgressIP**: Can be used alongside EgressIP to both control which external traffic is allowed and which source IP it uses
- **Namespaces**: Scoped per namespace; each namespace can have one EgressFirewall object
- **DNS**: The `dnsName` selector integrates with cluster DNS resolution for dynamic destination matching

## Exam-Relevant Points

- **Default behavior is ALLOW** — without an EgressFirewall, all egress traffic is permitted
- Rules are evaluated **in order** (first match wins)
- Only **one** of `cidrSelector`, `dnsName`, or `nodeSelector` can be set per rule — they are mutually exclusive
- Wildcard DNS: `*` matches **only one label** and can only appear at the **beginning** (e.g., `*.example.com`)
- Supported protocols: **tcp, udp, sctp**
- The API group is `k8s.ovn.org/v1` (not `network.openshift.io` — that was the older API)
- EgressFirewall is **namespace-scoped**, not cluster-scoped
- The `nodeSelector` destination type allows filtering egress to node IPs using standard label selectors

