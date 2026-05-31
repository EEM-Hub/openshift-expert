---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/multinetworkpolicy-k8s-cni-cncf-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-multinetwork.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:30



## Overview

MultiNetworkPolicy is a Custom Resource Definition (CRD) in OpenShift that extends Kubernetes NetworkPolicy functionality to additional network interfaces created via NetworkAttachmentDefinitions (net-attach-def). It uses the API group `k8s.cni.cncf.io/v1beta1` and is defined by the Network Plumbing Working Group. Its spec is identical to the standard Kubernetes NetworkPolicy, allowing ingress and egress traffic control on secondary (multus) networks.

## Key Concepts

- **MultiNetworkPolicy** applies network policy rules to **secondary networks** (additional interfaces attached via Multus CNI), not the primary pod network
- The CRD is **structurally identical** to Kubernetes `NetworkPolicy` — same fields for `podSelector`, `ingress`, `egress`, `policyTypes`
- **podSelector** (required) selects which pods the policy applies to; an empty selector selects all pods in the namespace
- **Ingress rules**: if the field is empty, **no traffic is allowed** (default deny inbound); if absent entirely and no policy selects the pod, all traffic is allowed
- **Egress rules**: if the field is empty, **all outgoing traffic is blocked** (default deny outbound)
- **policyTypes** valid values: `Ingress`, `Egress`, or both; defaults are inferred from the presence of ingress/egress rule sections
- **NetworkPolicyPeer** selectors: `podSelector`, `namespaceSelector`, `ipBlock` — `ipBlock` is mutually exclusive with the other two
- **ipBlock** requires `cidr` (e.g., `192.168.1.0/24`) and optionally `except` (CIDRs to exclude, must be within the CIDR range)
- Label selectors use `matchLabels` (AND-ed key/value pairs) and `matchExpressions` (operators: `In`, `NotIn`, `Exists`, `DoesNotExist`)
- Ports support `TCP`, `UDP`, or `SCTP`; protocol defaults to `TCP` if unspecified
- Port values can be **numerical or named ports**

## Commands and Syntax

**API Group/Version:** `k8s.cni.cncf.io/v1beta1`

**API Endpoints:**
- `GET /apis/k8s.cni.cncf.io/v1beta1/multi-networkpolicies` — list all (cluster-wide)
- `GET /apis/k8s.cni.cncf.io/v1beta1/namespaces/{namespace}/multi-networkpolicies` — list in namespace
- `POST /apis/k8s.cni.cncf.io/v1beta1/namespaces/{namespace}/multi-networkpolicies` — create
- `GET/PUT/PATCH/DELETE /apis/k8s.cni.cncf.io/v1beta1/namespaces/{namespace}/multi-networkpolicies/{name}` — CRUD on specific policy

**Example structure:**
```yaml
apiVersion: k8s.cni.cncf.io/v1beta1
kind: MultiNetworkPolicy
metadata:
  name: example-policy
  namespace: my-namespace
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 5432
  egress:
    - to:
        - ipBlock:
            cidr: 10.0.0.0/8
      ports:
        - protocol: TCP
          port: 443
```

## Relationships

- **Multus CNI / NetworkAttachmentDefinition**: MultiNetworkPolicy only applies to secondary networks created via `NetworkAttachmentDefinition` resources — it requires Multus to be configured
- **Kubernetes NetworkPolicy**: Structurally identical spec; standard NetworkPolicy applies to the primary pod network, MultiNetworkPolicy applies to additional interfaces
- **Network Plumbing Working Group**: The CRD follows the community specification from this CNCF working group
- **CNI plugins**: The underlying CNI plugin for the secondary network must support network policy enforcement for MultiNetworkPolicy to be effective

## Exam-Relevant Points

- MultiNetworkPolicy API group is `k8s.cni.cncf.io/v1beta1` — distinct from native `networking.k8s.io/v1` NetworkPolicy
- The **only required field** in `.spec` is `podSelector`
- Empty `ingress` array = **deny all inbound**; empty `egress` array = **deny all outbound**
- `ipBlock` **cannot** be combined with `podSelector` or `namespaceSelector` in the same peer entry
- When both `podSelector` and `namespaceSelector` are set on a peer, it selects pods matching the podSelector **in namespaces** matching the namespaceSelector (AND logic)
- The resource is **namespaced** — policies are created per namespace
- Protocol defaults to **TCP** when not specified
- `except` CIDRs in `ipBlock` must fall **within** the specified `cidr` range

