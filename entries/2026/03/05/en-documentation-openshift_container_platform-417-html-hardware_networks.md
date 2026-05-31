---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:23

## Overview
The Hardware Networks section of OpenShift Container Platform 4.17 documentation covers configuring Single Root I/O Virtualization (SR-IOV) and other hardware-specific network optimizations. This is a top-level landing page for the hardware networking subsystem.

## Key Concepts
- **Hardware networks** refer to networking features that leverage specific hardware capabilities (e.g., SR-IOV-capable NICs) for improved performance
- **SR-IOV (Single Root I/O Virtualization)** is the primary technology covered — it allows a single physical network adapter to present multiple virtual functions to pods, enabling near-native network performance
- Hardware networking is a distinct category from software-defined networking (OVN-Kubernetes, OpenShift SDN) and sits alongside it in the networking stack

## Commands and Syntax
- No specific commands on this landing page; detailed commands appear in sub-pages covering SR-IOV operator installation, network device configuration, and network attachment definitions

## Relationships
- **Networking layer**: Hardware networks complement the primary CNI (OVN-Kubernetes) by providing additional, high-performance network interfaces to pods
- **SR-IOV Operator**: Managed via an Operator that discovers SR-IOV-capable devices and configures virtual functions
- **Multus CNI**: Hardware network attachments are typically added as secondary interfaces via Multus (NetworkAttachmentDefinition resources)
- **Performance tuning**: Relates to Node Tuning Operator and low-latency workload configuration
- **Bare metal / infrastructure**: SR-IOV requires compatible physical NICs and is most relevant on bare-metal or certain IPI deployments

## Exam-Relevant Points
- SR-IOV is the key hardware networking technology in OpenShift — know what it does and why it's used (bypasses kernel networking stack for near-native I/O performance)
- Hardware networks are configured as **additional** (secondary) pod networks, not as the primary cluster network
- The **SR-IOV Network Operator** is required to manage SR-IOV resources in OpenShift
- SR-IOV virtual functions (VFs) are exposed to pods, while the physical function (PF) remains on the host
- This feature is primarily relevant to **telco, HPC, and low-latency workloads**

