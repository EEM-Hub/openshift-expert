---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/networkpolicy-networking-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-networkpolic.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:31



## Overview

This page documents the **NetworkPolicy** resource (`networking.k8s.io/v1`) in OpenShift Container Platform 4.17. NetworkPolicy is a Kubernetes-native API object that controls network traffic allowed to and from a set of Pods, using label selectors and rules for ingress and egress traffic filtering.

## Key Concepts

- **NetworkPolicy** is a namespaced resource that describes what network traffic is allowed for a set of Pods
- **podSelector** (required field) selects which pods the policy applies to; an empty podSelector matches all pods in the namespace
- **Ingress rules** control incoming traffic; if no NetworkPolicy selects a pod, all traffic is allowed by default
- **Egress rules** control outgoing traffic; beta-level since Kubernetes 1.8
- **Default deny behavior**: An empty `ingress` array blocks all incoming traffic; an empty `egress` array blocks all outgoing traffic
- **Additive policy**: Multiple NetworkPolicies selecting the same pod have their rules combined additively (union, not intersection)
- Traffic from a pod's **local node** is always allowed for ingress, regardless of NetworkPolicy rules
- **NetworkPolicyPeer** can be specified via three mechanisms: `podSelector`, `namespaceSelector`, or `ipBlock`
- When both `podSelector` and `namespaceSelector` are set on a peer, they are ANDed — selecting pods matching the podSelector in namespaces matching the namespaceSelector
- **IPBlock** uses CIDR notation (e.g., `192.168.1.0/24`, `2001:db8::/64`) with optional `except` CIDRs
- **policyTypes** valid values: `["Ingress"]`, `["Egress"]`, or `["Ingress", "Egress"]`
- If `policyTypes` is omitted, it defaults to `Ingress` always, plus `Egress` if egress rules are present
- **Ports** support TCP (default), UDP, and SCTP protocols
- **endPort** allows specifying port ranges (port to endPort, inclusive); cannot be used with named ports
- Items within `from`/`to` arrays and `ports` arrays are combined with logical OR

## Commands and Syntax

**API Group/Version:** `networking.k8s.io/v1`

**Key API Endpoints:**
```
# List all NetworkPolicies cluster-wide
GET /apis/networking.k8s.io/v1/networkpolicies

# CRUD within a namespace
GET    /apis/networking.k8s.io/v1/namespaces/{namespace}/networkpolicies
POST   /apis/networking.k8s.io/v1/namespaces/{namespace}/networkpolicies
DELETE /apis/networking.k8s.io/v1/namespaces/{namespace}/networkpolicies

# Single resource operations
GET    /apis/networking.k8s.io/v1/namespaces/{namespace}/networkpolicies/{name}
PUT    /apis/networking.k8s.io/v1/namespaces/{namespace}/networkpolicies/{name}
PATCH  /apis/networking.k8s.io/v1/namespaces/{namespace}/networkpolicies/{name}
DELETE /apis/networking.k8s.io/v1/namespaces/{namespace}/networkpolicies/{name}
```

**Supported parameters:** `dryRun` (for mutations), `fieldValidation` (`Ignore`, `Warn`, `Strict`)

## Relationships

- **Pods / LabelSelectors**: NetworkPolicies select target pods and peers via standard Kubernetes label selectors
- **Namespaces**: Policies are namespace-scoped; cross-namespace traffic requires `namespaceSelector` on peers
- **OVN-Kubernetes / OpenShift SDN**: The network plugin must support NetworkPolicy for enforcement to work
- **AdminNetworkPolicy / EgressNetworkPolicy**: OpenShift provides additional CRDs for cluster-scoped or egress-specific policies beyond the standard Kubernetes NetworkPolicy

## Exam-Relevant Points

- **An empty podSelector `{}` matches ALL pods in the namespace** — this is how you create a default-deny policy
- **Empty ingress array = deny all ingress**; empty egress array = deny all egress
- **No NetworkPolicy selecting a pod = all traffic allowed** (default allow)
- To create an **egress-only policy**, you must explicitly set `policyTypes: ["Egress"]`, otherwise it defaults to include Ingress
- Rules are **additive across policies** — if any policy allows the traffic, it is allowed; you cannot use NetworkPolicy to deny traffic that another policy allows
- **Protocol defaults to TCP** if not specified
- `endPort` creates inclusive port ranges but **cannot be used with named ports**
- `ipBlock.except` CIDRs **must fall within** the `ipBlock.cidr` range
- Traffic from the **pod's local node is always permitted** for ingress regardless of policies

