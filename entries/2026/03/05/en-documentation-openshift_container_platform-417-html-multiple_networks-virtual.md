---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks/virtual-routing-and-forwarding
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks-virtual.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:24

## Overview
This page covers Virtual Routing and Forwarding (VRF) in OpenShift Container Platform, explaining how VRF provides multi-tenancy through isolated routing tables and how the CNI VRF plugin enables network functions to share IP address spaces across different customers without conflicts.

## Key Concepts
- **VRF (Virtual Routing and Forwarding)** provides multi-tenancy by giving each tenant unique routing tables and different default gateways
- VRF devices combined with IP address rules create virtual routing and forwarding domains
- VRF only impacts **OSI Layer 3 and above** — L2 tools like LLDP are unaffected
- Processes bind sockets to VRF devices; packets use the routing table associated with that VRF device
- **Policy-based routing** (higher priority IP rules) can take precedence over VRF device rules
- The **CNI VRF plugin** allows IP address overlap with the OpenShift cluster's main IP address space
- VRF reduces permissions needed by Cloud-Native Network Functions (CNFs)
- VRF increases visibility of secondary network topologies

## Commands and Syntax
No specific commands or configuration examples are provided on this page — it is conceptual overview only.

## Relationships
- **CNI (Container Network Interface)**: VRF is implemented as a CNI plugin
- **Secondary/Multiple Networks**: VRF is a chapter within the Multiple Networks documentation; it enables secondary networks that may conflict with cluster CIDR
- **Cloud-Native Network Functions (CNF)**: Primary consumer of VRF, especially in telecommunications
- **Policy-based routing**: Works alongside VRF with higher priority rules
- **Multi-tenancy**: VRF is a mechanism for tenant isolation at the network layer

## Exam-Relevant Points
- VRF operates at **Layer 3 only** — does not affect Layer 2 protocols (LLDP)
- The CNI VRF plugin allows **overlapping IP addresses** with the cluster's main network CIDR
- Primary use case is **telecommunications** where CNFs connect to multiple customer networks sharing the same address space
- VRF provides **isolation** between different customers using the same IP addresses
- VRF **reduces permissions** needed by CNFs (mentioned twice in the doc, likely important)

