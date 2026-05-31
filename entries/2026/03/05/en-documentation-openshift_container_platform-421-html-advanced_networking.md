---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/advanced_networking
source: sources/en-documentation-openshift_container_platform-421-html-advanced_networking.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:34

## Overview
The Advanced Networking section in OpenShift Container Platform 4.21 covers specialized networking topics beyond basic cluster networking, including MTU changes, connectivity verification, Stream Control Transmission Protocol (SCTP), PTP (Precision Time Protocol) hardware, and secondary interface metrics.

## Key Concepts
- **MTU changes** — Ability to modify Maximum Transmission Unit settings for cluster networking
- **Connectivity verification** — Tools/mechanisms to verify network connectivity within the cluster
- **SCTP (Stream Control Transmission Protocol)** — Support for SCTP as an alternative transport protocol to TCP/UDP
- **PTP hardware** — Precision Time Protocol hardware support for high-accuracy time synchronization
- **Secondary interface metrics** — Monitoring and metrics collection for secondary network interfaces (e.g., those attached via Multus)

## Commands and Syntax
This is a landing/index page — no specific commands are listed. Detailed commands are in the sub-pages for each topic.

## Relationships
- Builds on top of **cluster networking** (OVN-Kubernetes, OpenShift SDN)
- **Secondary interfaces** relate to **Multus CNI** and additional network attachments
- **PTP** connects to workloads requiring precise timing (telecom, financial, industrial)
- **SCTP** is relevant for **telecom workloads** (5G, LTE signaling)
- **MTU changes** relate to underlying infrastructure network configuration and **migration** scenarios
- **Connectivity verification** ties into **cluster diagnostics and troubleshooting**

## Exam-Relevant Points
- Know that OpenShift supports **SCTP** as a transport protocol beyond TCP/UDP
- **PTP hardware** support is available for precision time synchronization use cases
- OpenShift provides mechanisms to **change MTU** post-installation
- **Secondary interface metrics** can be collected for non-primary pod network interfaces
- Advanced networking is distinct from basic networking configuration (SDN plugin selection, network policy, etc.)

