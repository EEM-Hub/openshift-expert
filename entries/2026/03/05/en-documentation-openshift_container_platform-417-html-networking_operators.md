---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:48

## Overview
This is the landing page for the Networking Operators section of OpenShift Container Platform 4.17 documentation. It covers the installation, configuration, and management of various networking-related Operators in OpenShift Container Platform. The page itself serves as an index to sub-topics rather than containing detailed content.

## Key Concepts
- **Networking Operators** are specialized Operators that manage networking functionality within an OpenShift cluster
- OpenShift uses the Operator pattern to manage networking components, meaning networking infrastructure is declaratively configured and reconciled by controllers
- This section is distinct from general "Networking" docs — it focuses specifically on the Operator-level management of network components

## Commands and Syntax
No specific commands are provided on this landing page. Sub-pages would contain Operator-specific installation and configuration procedures.

## Relationships
- **Cluster Network Operator (CNO)**: The primary networking operator that manages the cluster network (SDN/OVN-Kubernetes)
- **Ingress Operator**: Manages HAProxy-based IngressControllers for route/ingress traffic
- **DNS Operator**: Manages CoreDNS for cluster DNS resolution
- **MetalLB Operator**: Provides load-balancer services on bare-metal clusters
- **External DNS Operator**: Automates DNS record management with external providers
- **Ingress Node Firewall Operator**: Manages node-level firewall rules
- Related to broader **Networking** documentation (CNI plugins, routes, services, network policy)
- Related to **OperatorHub / OLM** for installing optional networking operators

## Exam-Relevant Points
- OpenShift manages networking through dedicated Operators rather than standalone daemons
- The Cluster Network Operator is installed by default and is not optional — it manages the pod network (OVN-Kubernetes is the default CNI from OCP 4.12+)
- The Ingress Operator is installed by default and manages the default IngressController
- The DNS Operator is installed by default and runs CoreDNS pods
- Optional networking operators (MetalLB, External DNS, Ingress Node Firewall) are installed via OperatorHub
- Understanding which networking operators are default vs. optional is a common exam topic

