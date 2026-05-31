---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/index
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-inde.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:46

## Overview
This is the landing page for the "Networking Operators" section of OpenShift Container Platform 4.17 documentation. It covers the installation, configuration, and management of various networking-related Operators in OpenShift Container Platform. The page itself serves as an index to sub-topics rather than containing detailed technical content.

## Key Concepts
- OpenShift Container Platform uses **dedicated Operators** to manage networking functionality, following the Operator pattern used throughout the platform.
- Networking Operators are distinct from the core cluster networking (SDN/OVN-Kubernetes CNI) — they provide additional networking capabilities as optional or supplementary components.
- These Operators follow the standard OCP Operator lifecycle: installation, configuration, and management.

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page.

## Relationships
- **Cluster Network Operator (CNO)**: The primary operator managing pod networking (OVN-Kubernetes, OpenShift SDN) — likely a sub-topic under this section.
- **DNS Operator**: Manages CoreDNS for cluster DNS resolution.
- **Ingress Operator**: Manages HAProxy-based Ingress Controllers for route/ingress traffic.
- **MetalLB Operator**: Provides load-balancer services on bare-metal clusters.
- **SR-IOV Network Operator**: Manages SR-IOV network devices for high-performance networking.
- **PTP Operator**: Manages Precision Time Protocol for time-sensitive workloads.
- **Kubernetes NMState Operator**: Manages node network configuration declaratively.
- Connects to broader topics: **OLM (Operator Lifecycle Manager)**, **OperatorHub**, and **cluster networking architecture**.

## Exam-Relevant Points
- Networking in OCP is managed through **multiple specialized Operators**, not a single monolithic component.
- Know which Operator is responsible for which networking function (e.g., Ingress Operator → routes, DNS Operator → CoreDNS, CNO → pod network).
- Networking Operators can be installed, configured, and managed independently, following standard Operator patterns.
- Understanding the separation of concerns between networking Operators is important for troubleshooting and architecture questions.

