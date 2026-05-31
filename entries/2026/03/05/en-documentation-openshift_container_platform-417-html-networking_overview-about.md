---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_overview/about-networking
source: sources/en-documentation-openshift_container_platform-417-html-networking_overview-about.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:49

## Overview
Red Hat OpenShift Networking is an ecosystem of features, plugins, and advanced networking capabilities that extends Kubernetes networking. It integrates ingress, egress, load balancing, high-performance throughput, security, inter- and intra-cluster traffic management, and role-based observability tooling for managing network traffic across one or multiple hybrid clusters.

## Key Concepts
- **Red Hat OpenShift Networking** is the umbrella term for all networking capabilities in OpenShift
- The **primary cluster network** is provided by a **Container Network Interface (CNI)** plugin
- **OVN-Kubernetes** is the **default** CNI network plugin (important: this replaced OpenShift SDN as default)
- Certified third-party CNI plugins can be used as alternative primary network plugins
- OpenShift supports **IPv4, IPv6, and dual-stack** addressing
- **Hybrid Linux-Windows host clusters** are supported for Windows-based workloads
- **Single-node OpenShift (SNO)** is a supported deployment topology

## Commands and Syntax
No specific commands on this overview page — it serves as an index to subtopics.

## Relationships
- **Cluster Network Operator** — manages the network plugin lifecycle
- **Ingress Operator** — handles TLS-encrypted web traffic (routes/ingress)
- **DNS Operator** — manages name assignment within the cluster
- **MetalLB Operator** — provides load balancing on **bare metal** clusters specifically
- **IP failover** — provides high-availability for services
- **Additional CNI plugins** — macvlan, ipvlan, **SR-IOV** for hardware network support
- **Red Hat OpenShift Service Mesh** — service discovery, load balancing, mTLS auth, failure recovery, metrics
- **Network Observability Operator** — network debugging and insights
- **Submariner** — inter-cluster networking (L3)
- **Red Hat Service Interconnect** — **layer 7** inter-cluster networking

## Exam-Relevant Points
- **OVN-Kubernetes is the default CNI plugin** — expect questions on which plugin is default
- OpenShift uses **four key operators** for networking: Cluster Network Operator, Ingress Operator, DNS Operator, and (on bare metal) MetalLB Operator
- **MetalLB is specifically for bare metal** clusters — not cloud deployments
- **SR-IOV** is listed as an additional hardware network option (high-performance use cases)
- **Dual-stack** (IPv4 + IPv6) is supported
- Know the distinction: **Submariner** = inter-cluster (L3), **Red Hat Service Interconnect** = inter-cluster (L7)
- The networking stack is built on top of **Kubernetes networking**, extending it with OpenShift-specific features

