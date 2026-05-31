---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/ovn-kubernetes_network_plugin
source: sources/en-documentation-openshift_container_platform-421-html-ovn-kubernetes_network_pl.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:53

## Overview
The OVN-Kubernetes network plugin is the default network plugin for OpenShift Container Platform (4.21). This page serves as the top-level landing page for in-depth documentation covering the architecture, configuration, and troubleshooting of OVN-Kubernetes in OpenShift.

## Key Concepts
- **OVN-Kubernetes** is the primary (default) network plugin for OpenShift Container Platform, replacing the earlier OpenShift SDN plugin.
- OVN-Kubernetes is built on **Open Virtual Network (OVN)**, which itself builds on **Open vSwitch (OVS)**.
- The documentation scope covers three pillars: **architecture**, **configuration**, and **troubleshooting**.
- This applies to OpenShift Container Platform **4.21** (and is available across many versions from 3.x through 4.21).

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Detailed commands would be found in the sub-pages covering:
- Network plugin configuration
- Troubleshooting procedures
- Network policy and traffic management

## Relationships
- **Cluster Networking**: OVN-Kubernetes is the CNI (Container Network Interface) plugin that implements pod-to-pod, pod-to-service, and external networking.
- **Network Policy**: OVN-Kubernetes enforces Kubernetes NetworkPolicy and OpenShift-specific network policy objects.
- **Migration from OpenShift SDN**: In earlier versions, migration paths existed from OpenShift SDN to OVN-Kubernetes; by 4.21 OVN-Kubernetes is the standard.
- **Ingress/Egress**: Works with Ingress Controllers and egress configurations for external traffic flow.
- **IPsec / Network encryption**: OVN-Kubernetes supports IPsec for encrypting cluster traffic.
- **Hybrid networking**: Supports hybrid overlay for Windows node networking in mixed clusters.

## Exam-Relevant Points
- OVN-Kubernetes is the **default network plugin** for OpenShift Container Platform 4.x.
- Know that OVN-Kubernetes handles **network policy enforcement** natively.
- Understand the three documentation areas: **architecture, configuration, troubleshooting** — exam questions may test knowledge across all three.
- OVN-Kubernetes is built on **OVN/OVS** — understanding this stack is important for troubleshooting questions.

