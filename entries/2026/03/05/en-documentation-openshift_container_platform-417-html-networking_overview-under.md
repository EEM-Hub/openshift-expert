---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_overview/understanding-networking
source: sources/en-documentation-openshift_container_platform-417-html-networking_overview-under.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:50

## Overview
This page provides a foundational overview of networking in OpenShift Container Platform 4.17, covering how pods communicate internally and how external traffic reaches cluster services. It introduces the built-in DNS system, the Ingress Operator (backed by HAProxy), the distinction between Routes and Ingress resources, and provides a comprehensive glossary of networking terms.

## Key Concepts

- **Pod networking**: Kubernetes allocates each pod an internal IP address; pods can communicate internally but are not externally accessible by default
- **Host network access**: Pods needing access to cloud metadata APIs (169.254.169.254 link-local) must set `spec.hostNetwork: true`, which grants privileged network access
- **Built-in DNS**: OpenShift includes a DNS server so services can be reached by DNS name, avoiding the fragility of environment-variable-based service discovery (which breaks when services are recreated with new IPs)
- **DNS Operator**: Deploys and manages **CoreDNS** for pod name resolution
- **Ingress Operator**: Deploys and manages **HAProxy-based Ingress Controllers** to route external traffic into the cluster
- **Routes vs Ingress**: Routes are OpenShift-specific and support advanced features (TLS re-encryption, TLS passthrough, blue-green split traffic); Ingress is the standard Kubernetes resource limited to HTTP/2, HTTPS, SNI, and TLS with certificate
- **Ingress Controller**: Runs as a pod inside the cluster; can be scaled and replicated like any other pod
- **Cluster Network Operator (CNO)**: Deploys and manages cluster network components including the CNI plugin selected at install time
- **MetalLB Operator**: Provides external IP addresses for `LoadBalancer`-type services on bare metal
- **SR-IOV Network Operator**: Manages SR-IOV network devices and attachments
- **Kubernetes NMState Operator**: State-driven network configuration across cluster nodes
- **External DNS Operator**: Provides name resolution for services/routes from external DNS providers
- **kube-proxy**: Runs on each node, forwards requests to correct containers, provides primitive load balancing

## Commands and Syntax

- **Host network access for a pod**:
  ```yaml
  spec:
    hostNetwork: true
  ```
- **endpointPublishingStrategy**: Configurable on Ingress Controller to define how endpoints are published (e.g., LoadBalancerService, HostNetwork, NodePortService)

## Relationships

- **DNS Operator → CoreDNS → Service discovery**: DNS eliminates dependency on environment variables for inter-service communication
- **Ingress Operator → Ingress Controller (HAProxy) → Routes/Ingress resources**: The operator manages controllers that implement both Route and Ingress objects
- **Cluster Network Operator → CNI plugin**: CNO manages the network plugin chosen at install time (e.g., OVN-Kubernetes)
- **Routes extend Ingress**: OpenShift auto-generates routes to satisfy Ingress resource conditions, adding TLS and traffic-splitting capabilities
- **MetalLB / AWS ALB Operator**: Platform-specific load balancer integrations for exposing services externally

## Exam-Relevant Points

- OpenShift uses **HAProxy** as the underlying technology for Ingress Controllers
- The **DNS Operator** deploys **CoreDNS** (not kube-dns)
- Routes support **TLS re-encryption**, **TLS passthrough**, and **blue-green traffic splitting** — features not available in standard Kubernetes Ingress
- Setting `spec.hostNetwork: true` grants **privileged** network access to the pod
- The **Cluster Network Operator (CNO)** is responsible for deploying the CNI plugin
- Services are discoverable via both DNS and environment variables, but DNS is preferred because environment variables break on service recreation
- The link-local CIDR `169.254.0.0/16` is **not reachable** from the pod network
- Backend services must be created **before** frontend pods if relying on environment-variable-based discovery
- The Ingress Controller runs as a **scalable pod** inside the cluster
- **MetalLB** adds external IPs for `LoadBalancer` services (important for bare-metal clusters)

