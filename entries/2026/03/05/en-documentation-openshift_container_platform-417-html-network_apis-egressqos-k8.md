---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/egressqos-k8s-ovn-org-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-egressqos-k8.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:27



## Overview

EgressQoS is a Custom Resource Definition (CRD) in OpenShift Container Platform (API group `k8s.ovn.org/v1`) that enables administrators to assign DSCP (Differentiated Services Code Point) values to egress traffic from pods within a namespace. Traffic is matched against EgressQoS rules and marked with the specified DSCP value, enabling Quality of Service differentiation for outbound network traffic. This resource is part of the OVN-Kubernetes networking stack.

## Key Concepts

- **EgressQoS** is a namespace-scoped resource that defines DSCP marking rules for pod egress traffic
- **DSCP (Differentiated Services Code Point)** is a field in IP packet headers used to classify and prioritize network traffic
- Each EgressQoS contains an array of **EgressQoSRule** objects under `.spec.egress`
- The only **required field** per rule is `dscp` (an integer value)
- **dstCIDR** is optional — when omitted, the rule applies to all egress traffic regardless of destination
- **podSelector** is optional — when omitted, the rule applies to all pods in the namespace
- podSelector uses standard Kubernetes label selectors (`matchLabels` and `matchExpressions`)
- matchExpressions operators: `In`, `NotIn`, `Exists`, `DoesNotExist`
- Status includes `conditions` array and a `status` string indicating whether the EgressQoS was applied successfully

## Commands and Syntax

**API Group/Version:** `k8s.ovn.org/v1`

**API Endpoints:**
- `GET /apis/k8s.ovn.org/v1/egressqoses` — list all EgressQoS across namespaces
- `GET/POST/DELETE /apis/k8s.ovn.org/v1/namespaces/{namespace}/egressqoses` — namespace-scoped CRUD
- `GET/PUT/PATCH/DELETE /apis/k8s.ovn.org/v1/namespaces/{namespace}/egressqoses/{name}` — single resource operations
- `/apis/k8s.ovn.org/v1/namespaces/{namespace}/egressqoses/{name}/status` — status subresource

**Example resource structure:**
```yaml
apiVersion: k8s.ovn.org/v1
kind: EgressQoS
metadata:
  name: example
  namespace: my-namespace
spec:
  egress:
  - dscp: 46                    # Required: DSCP value
    dstCIDR: "10.0.0.0/8"      # Optional: destination CIDR filter
    podSelector:                # Optional: pod label filter
      matchLabels:
        app: critical
```

## Relationships

- **OVN-Kubernetes**: EgressQoS is specific to the OVN-Kubernetes network plugin (`k8s.ovn.org` API group)
- **EgressIP / EgressFirewall / EgressNetworkPolicy**: Related egress-control CRDs that manage different aspects of egress traffic (IP source selection, firewall rules vs. QoS marking)
- **NetworkPolicy**: While NetworkPolicy controls traffic allow/deny, EgressQoS controls traffic prioritization
- **Namespaces**: EgressQoS is namespace-scoped; rules apply only to pods in the same namespace
- **Pod labels**: podSelector ties into Kubernetes label system for targeting specific workloads

## Exam-Relevant Points

- EgressQoS requires the **OVN-Kubernetes** network plugin — it is not available with other CNI plugins
- The resource is **namespace-scoped**, not cluster-scoped
- `dscp` is the only **required field** in each egress rule
- When `dstCIDR` is omitted, the DSCP marking applies to **all egress traffic**
- When `podSelector` is omitted, the rule applies to **all pods in the namespace**
- The API group is `k8s.ovn.org/v1` (not `openshift.io`)
- Traffic is checked against rules in order; matching traffic gets the DSCP value from the matching rule
- The status subresource provides conditions indicating whether the EgressQoS was successfully applied

