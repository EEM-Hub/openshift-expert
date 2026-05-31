---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_overview/index
source: sources/en-documentation-openshift_container_platform-417-html-networking_overview-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:50

## Overview
The Networking overview page serves as the entry point to OpenShift Container Platform 4.17's networking documentation. It introduces core networking concepts, basic networking architecture, and general networking tasks available within OCP.

## Key Concepts
- OpenShift Container Platform networking is built on top of Kubernetes networking primitives but extends them with additional capabilities
- The networking stack covers: pod networking, service networking, ingress/egress traffic management, DNS, and network policy
- OCP uses a **software-defined networking (SDN)** or **OVN-Kubernetes** model to provide the cluster network
- Every pod gets its own IP address — containers within a pod share the network namespace
- Services provide stable virtual IPs and DNS names for groups of pods
- Routes (OpenShift-specific) and Ingress objects expose services externally
- Network policies control traffic flow between pods and namespaces

## Commands and Syntax
*(This page is a navigational overview — specific commands appear in sub-pages. Key areas linked include:)*
- Cluster Network Operator configuration
- DNS Operator management
- Ingress and Route configuration
- Network policy creation
- Service mesh integration

## Relationships
- **Cluster Network Operator (CNO)**: Manages the cluster network plugin (OVN-Kubernetes or OpenShift SDN)
- **DNS Operator**: Provides name resolution for services and pods within the cluster
- **Ingress Controller / Router**: Handles external traffic into the cluster (connects to Routes/Ingress)
- **Network Policy**: Ties into RBAC and namespace isolation strategies
- **Multus CNI**: Enables multiple network interfaces on pods (connects to SR-IOV, Macvlan, etc.)
- **Service Mesh / Istio**: Layered networking for microservices observability and traffic management

## Exam-Relevant Points
- OVN-Kubernetes is the default network plugin starting in OCP 4.x (replacing OpenShift SDN as the preferred option)
- Every pod receives a unique IP from the cluster network CIDR — no NAT between pods
- **Routes** are an OpenShift-specific resource; **Ingress** is the upstream Kubernetes equivalent — OCP supports both
- The Cluster Network Operator manages network plugin lifecycle and configuration
- Network policies are namespace-scoped and use label selectors to define allowed traffic
- Understanding the difference between **cluster network** (pod-to-pod), **service network** (ClusterIP range), and **external network** (node/ingress) is fundamental

