---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/advanced_networking/index
source: sources/en-documentation-openshift_container_platform-417-html-advanced_networking-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:17

## Overview
This is the landing page for the Advanced Networking section of OpenShift Container Platform 4.17 documentation. It serves as an index for specialized networking topics beyond basic cluster networking, covering MTU changes, connectivity verification, Stream Control Transmission Protocol (SCTP), Precision Time Protocol (PTP) hardware, and secondary interface metrics.

## Key Concepts
- **Advanced networking** is a distinct category from basic OCP networking, covering specialized use cases
- Topics grouped under advanced networking include:
  - **MTU changes** — modifying Maximum Transmission Unit size for cluster networks
  - **Connectivity verification** — validating network connectivity within the cluster
  - **SCTP (Stream Control Transmission Protocol)** — a transport-layer protocol alternative to TCP/UDP, relevant for telecom workloads
  - **PTP (Precision Time Protocol) hardware** — hardware-based time synchronization for latency-sensitive workloads
  - **Secondary interface metrics** — monitoring and metrics for additional (non-primary) network interfaces on pods

## Commands and Syntax
No commands or configuration syntax provided on this landing page — content is in the sub-pages.

## Relationships
- Falls under the broader **Networking** domain in OCP
- **SCTP and PTP** are particularly relevant to **telecom/5G/NFV** use cases (closely related to OCP's role in edge and telco deployments)
- **Secondary interface metrics** relates to **Multus CNI** and multiple network attachments on pods
- **MTU changes** connect to the **cluster network operator** and **OVN-Kubernetes / OpenShift SDN** CNI plugins
- **Connectivity verification** relates to **network diagnostics** and cluster health

## Exam-Relevant Points
- Know that SCTP is supported in OCP as a transport protocol (not just TCP/UDP)
- PTP hardware support is an advanced networking feature in OCP — relevant for time-sensitive applications
- MTU changes are a post-installation advanced networking operation
- Secondary interfaces (via Multus) can expose metrics — understand that OCP supports multiple network interfaces per pod
- Connectivity verification is a built-in cluster capability for network troubleshooting

