---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:24

## Overview
This page introduces the "Multiple Networks" section of OpenShift Container Platform 4.17 documentation, which covers configuring and managing multiple network interfaces and virtual routing in OpenShift clusters. It serves as the landing page for topics related to primary networks, secondary networks, and virtual routing and forwarding (VRF).

## Key Concepts
- **Multiple network interfaces** — OCP supports attaching pods to more than one network, enabling workloads to separate traffic (e.g., management vs. data plane)
- **Primary networks** — The default cluster network that all pods connect to
- **Secondary networks** — Additional networks that can be attached to pods beyond the primary cluster network
- **Virtual Routing and Forwarding (VRF)** — Network isolation technique supported within OCP's multiple-network architecture

## Commands and Syntax
*(This landing page does not include specific commands or configuration syntax — those are found in the child pages.)*

## Relationships
- **Cluster Networking** — Multiple networks build on top of the base cluster networking configuration (CNI plugins, OVN-Kubernetes, OpenShift SDN)
- **Multus CNI** — The meta-plugin that enables attaching multiple network interfaces to pods (typically the underlying mechanism)
- **NetworkAttachmentDefinition (NAD)** — The CRD used to define secondary network configurations
- **SR-IOV** — One method for providing high-performance secondary network interfaces
- **Macvlan / Bridge / IPVLAN** — Additional CNI plugins commonly used for secondary networks
- **Network Policy** — May interact differently with secondary networks compared to the primary network

## Exam-Relevant Points
- OCP supports configuring **both primary and secondary networks** on pods
- **Virtual routing and forwarding (VRF)** is a supported capability for network isolation
- Understanding the distinction between **primary** and **secondary** networks is fundamental to OCP networking
- This is an OCP 4.17 feature area — multiple networks have been a core capability since OCP 4.x
- Candidates should know how to **set up and manage** multiple network interfaces, not just that they exist

