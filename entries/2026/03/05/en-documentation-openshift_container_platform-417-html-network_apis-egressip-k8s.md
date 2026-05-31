---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/egressip-k8s-ovn-org-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-egressip-k8s.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:26



## Overview

The EgressIP CRD (`k8s.ovn.org/v1`) allows OpenShift users to define a fixed, predictable source IP address for all egress traffic originating from pods that match the resource's selector criteria. This is a cluster-scoped resource managed by the OVN-Kubernetes network plugin, enabling organizations to present consistent IP addresses to external services (e.g., for firewall allowlisting).

## Key Concepts

- **EgressIP is a CRD** with API group `k8s.ovn.org/v1` — it is specific to OVN-Kubernetes networking
- **Purpose**: Assigns a fixed source IP to egress (outbound) traffic from selected pods, replacing the default node IP
- **`spec.egressIPs`** (required): List of egress IP addresses; supports both IPv4 and IPv6
- **`spec.namespaceSelector`** (required): Label selector determining which namespace(s) the egress IP applies to
- **`spec.podSelector`** (optional): Further narrows scope to specific pods within matched namespaces; if omitted, all pods in matched namespaces use the egress IP
- **Selector intersection**: When both `namespaceSelector` and `podSelector` are set, they are intersected — pods must match both
- **Label selector operators**: `In`, `NotIn`, `Exists`, `DoesNotExist`; `matchExpressions` requirements are ANDed together
- **Status tracking**: `.status.items[]` shows each assigned egress IP and its corresponding node — this is read-only
- **Cluster-scoped resource**: No namespace in the API path (`/apis/k8s.ovn.org/v1/egressips`)

## Commands and Syntax

```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressIP
metadata:
  name: example-egressip
spec:
  egressIPs:
    - "192.168.1.100"
    - "192.168.1.101"
  namespaceSelector:
    matchLabels:
      env: production
  podSelector:              # optional
    matchLabels:
      app: web
```

**API Endpoints:**
- `GET /apis/k8s.ovn.org/v1/egressips` — list all EgressIP objects
- `POST /apis/k8s.ovn.org/v1/egressips` — create an EgressIP
- `GET /apis/k8s.ovn.org/v1/egressips/{name}` — read a specific EgressIP
- `PUT /apis/k8s.ovn.org/v1/egressips/{name}` — replace an EgressIP
- `PATCH /apis/k8s.ovn.org/v1/egressips/{name}` — partially update
- `DELETE /apis/k8s.ovn.org/v1/egressips/{name}` — delete an EgressIP

## Relationships

- **OVN-Kubernetes**: EgressIP is an OVN-Kubernetes-specific feature; requires OVN-Kubernetes as the cluster network plugin
- **EgressFirewall / EgressNetworkPolicy**: Complementary CRDs — EgressFirewall controls *which* external destinations pods can reach; EgressIP controls *what source IP* is used
- **Node assignment**: Egress IPs are assigned to specific nodes (visible in `.status.items[]`); nodes must be labeled to host egress IPs
- **Namespace labels**: Relies on namespace labeling conventions for selector matching
- **NetworkPolicy**: Orthogonal — NetworkPolicy controls pod-to-pod and ingress traffic; EgressIP controls the source IP of outbound traffic

## Exam-Relevant Points

- EgressIP requires **both** `egressIPs` and `namespaceSelector` in the spec — they are mandatory fields
- `podSelector` is **optional**; when omitted, egress IP applies to **all pods** in matched namespaces
- The API group is `k8s.ovn.org/v1` (not `openshift.io`) — this is OVN-specific
- EgressIP supports **dual-stack** (both IPv4 and IPv6 addresses in the same resource)
- Status is **read-only** and shows the node-to-IP mapping for assigned egress IPs
- Each status item requires both `egressIP` and `node` fields — egress IPs are hosted on specific nodes
- EgressIP is a **cluster-scoped** resource (not namespaced)
- Label selector `matchExpressions` requirements are **ANDed** (all must match)

