---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/configuring_network_settings
source: sources/en-documentation-openshift_container_platform-421-html-configuring_network_setti.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:38

## Overview
This is the landing page for the "Configuring network settings" section of OpenShift Container Platform 4.21 documentation. It covers general networking configuration processes including node port services, IP address ranges, IP failover, and cluster-wide proxies.

## Key Concepts
- **Network configuration** in OpenShift encompasses multiple subsystems: node ports, IP addressing, failover, and proxies
- This is a top-level section under "Configuring network settings" — the actual detail lives in sub-pages
- Applies to OCP 4.21 (with versions available back to 3.0)

## Commands and Syntax
No specific commands provided on this landing page — content is distributed across sub-pages covering:
- Node port service configuration
- IP address range management
- IP failover setup
- Cluster-wide proxy configuration

## Relationships
- Parent topic: **OpenShift Container Platform networking** (general)
- Related sub-topics likely include:
  - **Cluster Network Operator (CNO)** — manages network plugin and configuration
  - **Ingress / Routes** — related to how traffic enters the cluster
  - **DNS configuration** — name resolution within and outside the cluster
  - **Network policies** — controlling pod-to-pod traffic
  - **Load balancing** — tied to node port services and IP failover

## Exam-Relevant Points
- Know the four key networking areas called out: **node port services**, **IP address ranges**, **IP failover**, and **cluster-wide proxies**
- Understand that network configuration is a distinct domain from network *policy* (which controls traffic flow) — this section is about infrastructure-level network settings
- IP failover provides high availability for external-facing IP addresses using VRRP (Virtual Router Redundancy Protocol)
- Cluster-wide proxy settings affect how all cluster components reach external resources

