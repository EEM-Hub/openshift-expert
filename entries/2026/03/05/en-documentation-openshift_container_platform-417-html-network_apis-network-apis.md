---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/network-apis
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-network-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:31

## Overview
This page provides a reference index of all Network API resources available in OpenShift Container Platform 4.17. It catalogs 21 Custom Resource Definitions (CRDs) and core Kubernetes resources that govern networking behavior — including traffic routing, egress control, network policy, multi-network attachment, and service exposure. Most are cluster-scoped or namespace-scoped objects managed by the OVN-Kubernetes network plugin or the Cluster Network Operator (CNO).

## Key Concepts

- **AdminNetworkPolicy** (`policy.networking.k8s.io/v1alpha1`) — Cluster-level network policy; part of the upstream AdminNetworkPolicy API (alpha).
- **BaselineAdminNetworkPolicy** (`policy.networking.k8s.io/v1alpha1`) — Cluster-level baseline policy, complementary to AdminNetworkPolicy.
- **AdminPolicyBasedExternalRoute** (`k8s.ovn.org/v1`) — Lets cluster admins define external gateway IPs for egress traffic from selected namespaces. OVN-specific.
- **CloudPrivateIPConfig** (`cloud.network.openshift.io/v1`) — Assigns private IPs to cloud VM NICs; managed by the network plugin, not user-editable. Compatibility level 1 (stable).
- **EgressFirewall** (`k8s.ovn.org/v1`) — Namespace-scoped rules controlling egress to external IPs. Rules evaluated in order; default is **allow** if no rule matches.
- **EgressIP** (`k8s.ovn.org/v1`) — Defines a fixed source IP for egress traffic from matching pods.
- **EgressQoS** (`k8s.ovn.org/v1`) — Marks egress traffic with DSCP values per destination CIDR.
- **EgressService** (`k8s.ovn.org/v1`) — Makes egress source IP equal to the LoadBalancer Service's ingress IP; optionally routes egress through a different network.
- **EgressRouter** (`network.operator.openshift.io/v1`) — Bridges pods to external systems; CNO creates a service, pod, and NAD from the CR. Compatibility level 1.
- **NetworkPolicy** (`networking.k8s.io/v1`) — Standard Kubernetes NetworkPolicy for pod traffic control.
- **MultiNetworkPolicy** (`k8s.cni.cncf.io/v1beta1`) — NetworkPolicy for additional (non-default) networks defined via NetworkAttachmentDefinitions.
- **NetworkAttachmentDefinition** (`k8s.cni.cncf.io/v1`) — Declares additional network interfaces for pods (Network Plumbing Working Group spec).
- **Route** (`route.openshift.io/v1`) — OpenShift-native resource exposing services via HTTP/HTTPS through the router. Host field is immutable after creation. HTTP/2 ALPN requires a custom (non-wildcard) certificate.
- **Ingress** (`networking.k8s.io/v1`) — Standard Kubernetes Ingress for HTTP(S) routing.
- **IngressClass** (`networking.k8s.io/v1`) — Defines Ingress classes; annotation `ingressclass.kubernetes.io/is-default-class: true` sets the default.
- **Service** (`v1`) — Core Kubernetes Service abstraction.
- **Endpoints** (`v1`) / **EndpointSlice** (`discovery.k8s.io/v1`) — Backend endpoint tracking for Services.
- **IPPool** / **OverlappingRangeIPReservation** (`whereabouts.cni.cncf.io/v1alpha1`) — Whereabouts IPAM for secondary networks.
- **PodNetworkConnectivityCheck** (`controlplane.operator.openshift.io/v1alpha1`) — Connectivity diagnostics. Compatibility level 4 (no stability guarantee).

## Commands and Syntax
No CLI commands on this page — it is an API reference index. Resources are manipulated via standard `oc`/`kubectl`:
```bash
oc get egressfirewall -n <namespace>
oc get egressip
oc get networkpolicy -n <namespace>
oc get routes -n <namespace>
oc get networkattachmentdefinitions -n <namespace>
oc get adminnetworkpolicy   # cluster-scoped
```

## Relationships

- **OVN-Kubernetes plugin** owns most egress CRDs: EgressFirewall, EgressIP, EgressQoS, EgressService, AdminPolicyBasedExternalRoute.
- **Cluster Network Operator (CNO)** manages EgressRouter and CloudPrivateIPConfig.
- **NetworkAttachmentDefinition** + **MultiNetworkPolicy** work together for secondary network security (Multus/Network Plumbing WG).
- **Route** vs **Ingress**: Route is OpenShift-native; Ingress is upstream Kubernetes. Both expose services externally but Route offers TLS and HTTP/2 options natively.
- **Endpoints** / **EndpointSlice** back **Service** objects.
- **IPPool** / **OverlappingRangeIPReservation** support Whereabouts IPAM used with secondary NetworkAttachmentDefinitions.

## Exam-Relevant Points

- EgressFirewall **default behavior is allow** when no rule matches or no EgressFirewall exists.
- EgressFirewall rules are evaluated **in order** (first match wins).
- Route `host` field is **immutable** after creation; oldest route wins on conflicts.
- HTTP/2 ALPN on Routes requires a **custom (non-wildcard) certificate** — not supported with the default certificate.
- CloudPrivateIPConfig is **not user-editable** — changes are overwritten by the network plugin.
- AdminNetworkPolicy and BaselineAdminNetworkPolicy are **cluster-scoped** (v1alpha1).
- EgressIP provides a **fixed source IP** for egress from matching pods.
- EgressService makes egress source IP match the **LoadBalancer ingress IP**.
- MultiNetworkPolicy applies NetworkPolicy semantics to **secondary networks** (net-attach-def).
- PodNetworkConnectivityCheck is **compatibility level 4** — no stability guarantees.
- IngressClass default is set via the annotation `ingressclass.kubernetes.io/is-default-class: true`.

