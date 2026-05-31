---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks/index
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:21

## Overview
The Hardware Networks section of OpenShift Container Platform 4.17 documentation covers configuring Single Root I/O Virtualization (SR-IOV) and other hardware-specific network optimizations. This is a top-level landing page for the hardware networking subsystem.

## Key Concepts
- **Hardware networks** refer to networking features that leverage specific hardware capabilities (NICs, network adapters) for improved performance
- **SR-IOV (Single Root I/O Virtualization)** is the primary technology covered — it allows a single physical network adapter to present multiple virtual functions to pods, enabling near-native network performance
- Hardware networking is a distinct category from software-defined networking (OVN-Kubernetes, OpenShift SDN) and focuses on bypassing the kernel networking stack for performance-critical workloads

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. Specific commands appear in the sub-pages covering SR-IOV operator installation, network device configuration, and network attachment definitions.

## Relationships
- **Networking model**: Hardware networks sit alongside the primary cluster network (OVN-Kubernetes) as additional/secondary networks attached to pods
- **Multus CNI**: Hardware networks are typically consumed via Multus, which allows pods to have multiple network interfaces
- **SR-IOV Operator**: The main operator for managing SR-IOV hardware network resources in OpenShift
- **Network Attachment Definitions**: The Kubernetes resource used to make hardware networks available to pods
- **Performance tuning**: Hardware networks relate to broader performance optimization topics (DPDK, real-time workloads, low-latency networking)

## Exam-Relevant Points
- SR-IOV is the primary hardware networking technology in OpenShift Container Platform
- Hardware networks provide near-native network performance by allowing pods direct access to virtual functions on physical NICs
- This is categorized separately from the standard cluster networking (SDN/OVN) — it represents **additional** network interfaces for pods
- Understanding when to use hardware networks (high-throughput, low-latency, telco/NFV workloads) vs. standard pod networking is important

