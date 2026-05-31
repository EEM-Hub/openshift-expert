---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/hardware_networks
source: sources/en-documentation-openshift_container_platform-421-html-hardware_networks.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:40

## Overview
The Hardware Networks section of OpenShift Container Platform 4.21 documentation covers configuring hardware-specific networking features, primarily Single Root I/O Virtualization (SR-IOV) and other hardware-level network optimizations for high-performance workloads.

## Key Concepts
- **SR-IOV (Single Root I/O Virtualization)**: A PCI specification that allows a single physical network device to appear as multiple virtual network devices, enabling direct hardware access from pods for near-native network performance.
- **Hardware-specific network optimizations**: Configurations that bypass standard software-defined networking layers to achieve lower latency and higher throughput.
- This is a top-level section — the actual detailed content lives in sub-pages covering SR-IOV operator installation, network device configuration, and related topics.

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Detailed procedures exist in the child pages covering SR-IOV operator deployment and network attachment definitions.

## Relationships
- **Networking model**: Hardware networks supplement the standard OVN-Kubernetes or OpenShift SDN cluster networking by providing additional, high-performance network interfaces to pods.
- **Operators**: SR-IOV functionality is managed by the **SR-IOV Network Operator**, installed via OperatorHub/OLM.
- **Multus CNI**: Hardware network interfaces are attached as secondary networks via Multus, using `NetworkAttachmentDefinition` resources.
- **Performance tuning**: Closely related to the Node Tuning Operator and performance profiles for telco/NFV workloads.
- **Machine Config**: Node-level kernel and driver settings (e.g., IOMMU, hugepages) often required alongside SR-IOV.

## Exam-Relevant Points
- SR-IOV enables **near-native network performance** by allowing pods direct access to virtual functions (VFs) on physical NICs.
- SR-IOV is a key technology for **telco/NFV** and **low-latency** use cases on OpenShift.
- The **SR-IOV Network Operator** is the supported method for managing SR-IOV resources in OpenShift.
- Hardware networks are configured as **additional (secondary) networks**, not as replacements for the primary cluster network.

