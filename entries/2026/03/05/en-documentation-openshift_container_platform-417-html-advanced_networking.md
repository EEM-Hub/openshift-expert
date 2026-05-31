---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/advanced_networking
source: sources/en-documentation-openshift_container_platform-417-html-advanced_networking.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:18

## Overview
The Advanced Networking section in OpenShift Container Platform 4.17 covers specialized networking topics beyond basic cluster networking, including MTU changes, connectivity verification, Stream Control Transmission Protocol (SCTP), Precision Time Protocol (PTP) hardware, and secondary interface metrics.

## Key Concepts
- **MTU changes** — Modifying Maximum Transmission Unit sizes for cluster networks
- **Connectivity verification** — Tools/mechanisms to verify network connectivity within the cluster
- **SCTP (Stream Control Transmission Protocol)** — A transport-layer protocol supported as an advanced networking feature in OCP
- **PTP (Precision Time Protocol) hardware** — Hardware-based precision time synchronization for nodes
- **Secondary interface metrics** — Monitoring and metrics collection for secondary (non-primary) network interfaces

## Commands and Syntax
No specific commands provided on this index page — each subtopic has its own detailed page.

## Relationships
- Builds on top of the base **Cluster Networking** configuration (SDN/OVN-Kubernetes)
- **SCTP** relates to workloads requiring multi-streaming transport (e.g., telecom/5G)
- **PTP** relates to **node configuration** and is critical for telco/RAN workloads requiring sub-microsecond time sync
- **Secondary interface metrics** connects to **Multus CNI** and multiple network attachments
- **MTU changes** affect both **cluster network operator** configuration and **node network state**

## Exam-Relevant Points
- Know that OCP supports SCTP as an advanced protocol option beyond TCP/UDP
- PTP hardware support is a distinct advanced networking feature (important for telco use cases)
- MTU changes are classified as an advanced networking operation (not a day-1 install config change)
- Secondary interfaces can be monitored via dedicated metrics (ties into Multus/multiple networks)
- Connectivity verification is a built-in capability for troubleshooting network issues

