---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security/zero-trust-networking
source: sources/en-documentation-openshift_container_platform-417-html-network_security-zero-tru.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:42

## Overview

Zero trust networking in OpenShift Container Platform is a security architecture that assumes every interaction begins in an untrusted state, eliminating reliance on implicit trust models or perimeter-based security. OpenShift provides built-in zero trust capabilities (IPsec, NetworkPolicy, service certificates) without requiring application changes, and integrates with additional Red Hat products (Service Mesh, cert-manager, ACS, RHACM) for deeper zero trust implementation.

## Key Concepts

- **Zero trust premise**: Every interaction starts untrusted — no implicit trust from being "inside the firewall"
- **Root of trust**: Chain of trust from certificates back to a root CA; OpenShift creates a cluster CA at install time
- **Service certificates**: Cluster-signed, 26-month TTL, auto-rotated at 13 months, can be manually rotated
- **mTLS (Mutual TLS)**: Both sides of a connection authenticate each other; Service Mesh provides transparent mTLS upgrade
- **IPsec**: OVN-Kubernetes supports transparent pod-to-pod IPsec encryption and north-south egress IPsec
- **NetworkPolicy / AdminNetworkPolicy**: Kubernetes-native objects for network isolation and inter-service authorization
- **SPIFFE**: Used by Service Mesh for remote attestation of workload identity across clusters
- **JWT (JSON Web Token)**: Used for request-level authentication in Service Mesh
- **Endpoint security**: SecureBoot ensures nodes run trusted software; image signature verification ensures only signed images run

## Commands and Syntax

No specific CLI commands on this page — it is an architectural overview. Key objects and features referenced:

- `NetworkPolicy` — Kubernetes network isolation
- `AdminNetworkPolicy` — Cluster-scoped network policy (OVN-Kubernetes)
- `EgressFirewall` — OpenShift Networking egress control
- `Certificate` CRDs — cert-manager certificate requests, mounted as secrets
- Egress IP feature — source IP identification for cluster-originated traffic

## Relationships

| Zero Trust Capability | OCP Built-in | Service Mesh | cert-manager | ACS/RHACM |
|---|---|---|---|---|
| Root of trust (CA) | Cluster CA, service certs | Uses certs | External CA integration | — |
| Traffic encryption | IPsec (pod-to-pod, egress) | mTLS | Certificate provisioning | — |
| Identity & authentication | Service certs, SSO | mTLS, JWT | Cert lifecycle mgmt | — |
| Inter-service authz | NetworkPolicy, AdminNetworkPolicy | L4/L7 Istio policies | — | — |
| Transaction verification | — | L7 inspection, JWT | — | — |
| Risk assessment | — | Visualization via console | — | ACS visualization |
| Policy enforcement | — | RBAC for policies | — | ACS engine, RHACM centralized |
| Observability | Network Observability Operator | Kiali traffic monitoring | — | RHACM anomaly detection |
| Endpoint security | SecureBoot, image signatures | — | — | — |
| External trust | — | SPIFFE attestation | Delegated CAs | — |

Also connects to: **OpenShift Distributed Tracing Platform** (distributed request tracing), **Red Hat Trusted Artifact Signer** (signed container images in build chains).

## Exam-Relevant Points

- Zero trust = never trust, always verify; contrasts with perimeter-based security
- OpenShift cluster CA is created **at installation** — service certs have **26-month TTL**, auto-rotate at **13 months**
- **IPsec** provides pod-to-pod encryption transparently via OVN-Kubernetes; also supports north-south egress encryption
- **NetworkPolicy** and **AdminNetworkPolicy** enforce network isolation at the platform level without app changes
- **Service Mesh** provides: transparent mTLS, L4/L7 authorization, JWT request auth, traffic observability (Kiali), SPIFFE attestation
- **cert-manager Operator** integrates with external CAs and manages certificate lifecycle via CRDs
- **Network Observability Operator** enables inspection, monitoring, and alerting on pod/node network connections
- **Red Hat ACS** provides policy enforcement and advanced visualization; **RHACM** provides centralized multi-cluster policy control
- **SecureBoot** + **image signature verification** = endpoint security (trusted platform + trusted workloads)
- Zero trust capabilities can be added **without changing application code** (IPsec, mTLS via mesh, NetworkPolicy)

