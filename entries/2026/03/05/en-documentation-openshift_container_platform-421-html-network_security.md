---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/network_security
source: sources/en-documentation-openshift_container_platform-421-html-network_security.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:50

## Overview
This is the landing page for the Network Security section of OpenShift Container Platform 4.21 documentation. It covers how to implement and manage network security features, primarily network policies and egress firewalls, to secure and control network traffic within an OpenShift cluster.

## Key Concepts
- **Network Policies** — Kubernetes-native resources that control pod-to-pod and pod-to-external traffic at L3/L4 using label selectors, namespace selectors, and CIDR blocks
- **Egress Firewalls** — OpenShift-specific feature (EgressFirewall CR) that controls outbound traffic from pods in a namespace to external destinations
- **Network security in OCP** is implemented at the CNI/SDN layer and enforced by the network plugin (OVN-Kubernetes is the default since OCP 4.x)
- Network policies are **deny-by-default** when any policy selects a pod — unselected pods allow all traffic
- Egress firewalls operate per-namespace and can filter by DNS name, IP address, or CIDR range

## Commands and Syntax
```yaml
# Example NetworkPolicy — deny all ingress to pods with role=db
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-db
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
  - Ingress
```

```yaml
# Example EgressFirewall — allow DNS, deny all other egress
apiVersion: k8s.ovn.org/v1
kind: EgressFirewall
metadata:
  name: default
  namespace: my-project
spec:
  egress:
  - type: Allow
    to:
      dnsName: "*.example.com"
  - type: Deny
    to:
      cidrSelector: 0.0.0.0/0
```

```bash
# List network policies in a namespace
oc get networkpolicy -n <namespace>

# Describe an egress firewall
oc get egressfirewall -n <namespace>
```

## Relationships
- **Networking / OVN-Kubernetes** — network policies and egress firewalls are enforced by the cluster's CNI plugin
- **RBAC / Security** — network security complements RBAC and SCC by controlling traffic at the network layer
- **Ingress / Routes** — ingress traffic from outside the cluster is governed by Routes/Ingress objects, while network policies govern intra-cluster traffic
- **Egress IPs / Egress Routers** — related features for controlling how traffic exits the cluster (source IP assignment)
- **Multitenancy** — network policies are a key mechanism for namespace isolation in multi-tenant clusters

## Exam-Relevant Points
- Network policies are **additive** — if multiple policies select a pod, the union of their rules applies
- A pod with **no network policies** selecting it allows all ingress and egress by default
- **EgressFirewall** is limited to **one per namespace** (OVN-Kubernetes)
- Network policies use `podSelector`, `namespaceSelector`, and `ipBlock` for selecting traffic sources/destinations
- The `policyTypes` field determines whether a policy applies to `Ingress`, `Egress`, or both
- OVN-Kubernetes is the default and recommended network plugin in OCP 4.x — it supports both NetworkPolicy and EgressFirewall
- Network policies operate at **L3/L4** (IP and port level), not L7 (no HTTP path/header filtering)

