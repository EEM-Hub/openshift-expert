---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/adminnetworkpolicy-policy-networking-k8s-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-adminnetwork.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:24



## Overview

AdminNetworkPolicy (ANP) is a **cluster-scoped** Kubernetes resource (`policy.networking.k8s.io/v1alpha1`) in OpenShift 4.17 that allows cluster administrators to enforce network traffic policies with higher precedence than namespace-scoped NetworkPolicies. It provides centralized, priority-based control over ingress and egress traffic across the cluster.

## Key Concepts

- **Cluster-level resource** — unlike NetworkPolicy which is namespace-scoped, ANP applies across the entire cluster
- **API group**: `policy.networking.k8s.io/v1alpha1` (alpha API)
- **Required fields**: `metadata`, `spec`; within spec: `priority` and `subject` are required
- **Priority**: integer 0–1000. **Lower values = higher precedence**. Behavior is undefined if two ANPs share the same priority
- **Subject**: defines which pods the policy applies to; **host-networked pods are excluded**
- **Three actions** for rules:
  - **Allow** — permits traffic even if a NetworkPolicy would deny it
  - **Deny** — blocks the traffic
  - **Pass** — skips remaining ANP rules, delegates to NetworkPolicies, then to BaselineAdminNetworkPolicy
- **Rule limit**: max 100 ingress rules and 100 egress rules per ANP instance
- **Rule ordering within an ANP**: rules listed first have higher precedence
- **Precedence hierarchy**: ANP > NetworkPolicy > BaselineAdminNetworkPolicy
- **Peer types for egress**: namespaces, pods, nodes (Extended/experimental), networks/CIDR (Extended/experimental)
- **Peer types for ingress**: namespaces, pods (no nodes or networks selectors for ingress)
- **Networks peer**: supports CIDR notation, max 25 CIDRs; covers both external and internal cluster traffic (allowing/denying `0.0.0.0/0` affects pod-to-pod traffic too)
- **Ports**: can match by port number, port range (start/end), or named port (Extended/experimental); protocol defaults to TCP
- Selectors use standard Kubernetes label selectors (`matchLabels`, `matchExpressions` with operators In, NotIn, Exists, DoesNotExist)

## Commands and Syntax

```yaml
apiVersion: policy.networking.k8s.io/v1alpha1
kind: AdminNetworkPolicy
metadata:
  name: example-anp
spec:
  priority: 50          # 0-1000, lower = higher precedence
  subject:              # which pods this policy targets
    namespaces:
      matchLabels:
        env: production
  ingress:
    - name: "allow-monitoring"
      action: Allow
      from:
        - namespaces:
            matchLabels:
              role: monitoring
      ports:
        - portNumber:
            port: 8080
            protocol: TCP
  egress:
    - name: "deny-external"
      action: Deny
      to:
        - networks:
            - "0.0.0.0/0"
    - name: "allow-dns"
      action: Allow
      to:
        - pods:
            namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: openshift-dns
            podSelector: {}
      ports:
        - portNumber:
            port: 53
            protocol: UDP
```

## Relationships

- **BaselineAdminNetworkPolicy** — the fallback counterpart; ANP rules are evaluated first, then NetworkPolicies, then BaselineAdminNetworkPolicy
- **NetworkPolicy** — namespace-scoped standard K8s resource; ANP `Allow`/`Deny` actions override NetworkPolicy decisions; `Pass` delegates to NetworkPolicy
- **OVN-Kubernetes** — the CNI plugin in OpenShift that implements ANP
- **Namespace/Pod selectors** — reuses standard Kubernetes label selector semantics
- **Nodes peer** (experimental) — allows egress rules to target node IPs directly

## Exam-Relevant Points

- ANP is **cluster-scoped** and uses API version `policy.networking.k8s.io/v1alpha1`
- **Priority 0–1000**: lower number = higher precedence; two ANPs must NOT share the same priority
- The three actions (**Allow, Deny, Pass**) and their exact behavior — especially that `Allow` overrides NetworkPolicy denials and `Pass` delegates evaluation downstream
- **Evaluation order**: ANP (by priority) → NetworkPolicy → BaselineAdminNetworkPolicy
- **Host-networked pods are never selected** as subjects or peers
- Max **100 rules** per direction (ingress/egress) per ANP
- Within an ANP, **rule order matters** — earlier rules take precedence
- `networks` CIDR peer on egress affects **all traffic including pod-to-pod** if a broad CIDR like `0.0.0.0/0` is used
- Ingress peers support only **namespaces** and **pods**; egress additionally supports **nodes** and **networks**
- If no ports are specified, the rule matches **all ports**
- Port protocol defaults to **TCP** if not specified

