---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/baselineadminnetworkpolicy-policy-networking-k8s-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-baselineadmi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:25



## Overview
BaselineAdminNetworkPolicy (BANP) is a cluster-level resource in OpenShift Container Platform 4.17, part of the AdminNetworkPolicy API (`policy.networking.k8s.io/v1alpha1`). It defines default network traffic rules (ingress/egress) that apply to selected pods **only when no AdminNetworkPolicy or NetworkPolicy rules already match the traffic**. It acts as a fallback/baseline policy layer.

## Key Concepts
- **Cluster-scoped resource** — applies across the entire cluster, not namespaced
- **API group**: `policy.networking.k8s.io/v1alpha1` (alpha-level API)
- **Lowest precedence in the policy hierarchy**: BANP rules only apply when traffic is NOT matched by any AdminNetworkPolicy (ANP) or standard NetworkPolicy
- **Subject**: defines which pods the policy applies to; **host-networked pods are excluded** from subject selection
- **Actions supported**: `Allow` and `Deny` (no `Pass` action — that is ANP-only)
- **Rule limit**: maximum of **100 egress rules** and **100 ingress rules** per BANP instance
- **Rule precedence within a BANP**: determined by **order of appearance** — rules listed first have highest precedence
- **No rules = no effect**: BANPs with no egress rules don't affect egress; same for ingress
- **Required fields**: `metadata`, `spec`, and within spec: `subject`
- **Peer types for egress**: `namespaces`, `pods`, `nodes` (experimental), `networks` (CIDR blocks, experimental)
- **Peer types for ingress**: `namespaces`, `pods` (no `nodes` or `networks` for ingress)
- **Networks peer**: supports up to **25 CIDRs**; matches cluster-internal traffic too (e.g., `0.0.0.0/0` affects pod-to-pod)
- **Port selection**: by `portNumber`, `portRange`, or `namedPort` (experimental); protocols: TCP, UDP, SCTP (default: TCP)
- **Fail closed**: if an unknown peer option is observed, consumers must fail closed

## Commands and Syntax
```yaml
apiVersion: policy.networking.k8s.io/v1alpha1
kind: BaselineAdminNetworkPolicy
metadata:
  name: default
spec:
  subject:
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
```

**Port range example:**
```yaml
ports:
  - portRange:
      start: 8000
      end: 9000
      protocol: TCP
```

**Pod selector peer:**
```yaml
to:
  - pods:
      namespaceSelector:
        matchLabels:
          team: backend
      podSelector:
        matchLabels:
          app: database
```

## Relationships
- **AdminNetworkPolicy (ANP)**: higher precedence than BANP; ANP has a `Pass` action that explicitly defers to BANP/NetworkPolicy. BANP only evaluates traffic that ANP did not match or passed.
- **NetworkPolicy**: standard Kubernetes NetworkPolicy also takes precedence over BANP. BANP is the final fallback.
- **Policy evaluation order**: ANP → NetworkPolicy → BANP
- **Label selectors**: uses standard Kubernetes label selectors (`matchLabels`, `matchExpressions`) consistent with all other Kubernetes resources
- **Nodes peer** (experimental): allows targeting node-level traffic, bridging network policy with node selection

## Exam-Relevant Points
- BANP is **v1alpha1** — it is an alpha API, not GA
- BANP applies **only when no ANP or NetworkPolicy matches** — it is the lowest-priority policy layer
- Maximum **100 rules** each for ingress and egress per BANP
- Rule precedence is **top-to-bottom** (order in the list matters)
- Only **Allow** and **Deny** actions are supported (unlike ANP which also supports **Pass**)
- **Host-networked pods are excluded** from BANP subject and peer selection
- The `networks` CIDR peer affects **all traffic including cluster-internal** — to avoid blocking pod-to-pod traffic when using `0.0.0.0/0`, add a `Pass` rule (at ANP level) for pod traffic first
- Networks supports a maximum of **25 CIDRs** per peer
- Ingress peers do **not** support `nodes` or `networks` — only `namespaces` and `pods`
- If no ports are specified, the rule matches **all ports**
- Default protocol when not specified is **TCP**

