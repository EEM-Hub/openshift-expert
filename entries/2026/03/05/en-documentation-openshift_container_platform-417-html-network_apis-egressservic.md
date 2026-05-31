---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/egressservice-k8s-ovn-org-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-egressservic.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:27



## Overview

The EgressService CRD (`k8s.ovn.org/v1`) allows users to control the source IP of egress traffic originating from pods that are endpoints of a LoadBalancer Service. It can set the source IP to the LoadBalancer's ingress IP and optionally route egress traffic through a different network (e.g., via VRF mapping). This is an OVN-Kubernetes-specific resource available in OpenShift 4.17.

## Key Concepts

- **EgressService** is a namespaced CRD that pairs with a LoadBalancer Service to control egress source IP behavior
- **`sourceIPBy`** has two modes:
  - `LoadBalancerIP` — sets the source IP of egress packets to the Service's LoadBalancer ingress IP
  - `Network` — uses the interface IP of the specified network (typically the node's IP via existing masquerade/SNAT rules)
- **`network`** field specifies an alternate network for egress traffic, typically implemented as a VRF mapping (numeric ID or string name of a routing table); omitting it uses the default host routing
- **`nodeSelector`** limits which nodes can handle the service's traffic (only applies when `sourceIPBy=LoadBalancerIP`); uses standard label selectors with `matchLabels` and `matchExpressions`
- **Status `host` field** shows the node selected to handle traffic; when `sourceIPBy=Network`, this is set to `"ALL"`

## Commands and Syntax

API group and version: `k8s.ovn.org/v1`

**API Endpoints:**
- `GET /apis/k8s.ovn.org/v1/egressservices` — list all EgressServices cluster-wide
- `POST /apis/k8s.ovn.org/v1/namespaces/{namespace}/egressservices` — create an EgressService
- `GET|PUT|PATCH|DELETE /apis/k8s.ovn.org/v1/namespaces/{namespace}/egressservices/{name}` — CRUD on a specific EgressService
- `.../egressservices/{name}/status` — read/update status subresource

**Example spec structure:**
```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressService
metadata:
  name: my-egress-svc
  namespace: my-ns
spec:
  sourceIPBy: LoadBalancerIP
  network: ""  # optional, default host routing
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/worker: ""
```

## Relationships

- **LoadBalancer Services** — EgressService must correspond to an existing LoadBalancer Service; it controls egress behavior for pods backing that Service
- **OVN-Kubernetes** — this CRD is specific to the OVN-Kubernetes network plugin (`k8s.ovn.org` API group)
- **VRF / Multiple Networks** — the `network` field ties into VRF-based routing tables and multi-network configurations
- **EgressIP** — related but different; EgressIP assigns a stable source IP to pods in a namespace, while EgressService ties source IP to a LoadBalancer Service's ingress IP
- **Node Selectors** — uses standard Kubernetes label selector semantics (same as used in pod scheduling)

## Exam-Relevant Points

- EgressService is an **OVN-Kubernetes-only** feature (API group `k8s.ovn.org/v1`)
- The CRD makes egress packets from LoadBalancer Service pods use the **LoadBalancer ingress IP as the source IP** — this is the primary use case
- When `sourceIPBy=LoadBalancerIP`, traffic is pinned to a **single node** (shown in `.status.host`); when `sourceIPBy=Network`, the status host is `"ALL"`
- The `nodeSelector` field **only applies** when `sourceIPBy=LoadBalancerIP`
- The `network` field enables routing egress through an **alternate network/VRF** rather than the default routing table
- This is a **namespaced** resource (not cluster-scoped)

