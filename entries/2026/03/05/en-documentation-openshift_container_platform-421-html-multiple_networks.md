---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/multiple_networks
source: sources/en-documentation-openshift_container_platform-421-html-multiple_networks.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:49

## Overview
This page is the landing page for the "Multiple Networks" section of OpenShift Container Platform 4.21 documentation. It covers configuring and managing multiple network interfaces and virtual routing in OpenShift Container Platform, including primary networks, secondary networks, and virtual routing and forwarding (VRF).

## Key Concepts
- **Multiple networks**: OpenShift supports attaching pods to more than one network interface beyond the default cluster network.
- **Primary networks**: The main cluster network used by all pods for default connectivity.
- **Secondary networks**: Additional network interfaces that can be attached to pods for specialized traffic (e.g., storage, management, multi-tenant isolation).
- **Virtual Routing and Forwarding (VRF)**: A technology that allows multiple independent routing tables to coexist on the same node, enabling network segmentation.

## Commands and Syntax
*(The landing page itself does not include specific commands — these are contained in the sub-pages of this section.)*

## Relationships
- **Cluster networking foundation**: Builds on top of the core CNI (Container Network Interface) and the cluster's primary network plugin (OVN-Kubernetes or OpenShift SDN).
- **Multus CNI**: The underlying meta-plugin that enables attaching multiple network interfaces to pods; this section's features depend on Multus.
- **NetworkAttachmentDefinition (NAD)**: The CRD used to define secondary network configurations — a core object in this topic area.
- **SR-IOV, Macvlan, Bridge, IPVLAN**: Specific secondary network types documented under this section.
- **Pod networking / SDN**: Multiple networks extend the default pod networking model.

## Exam-Relevant Points
- OpenShift supports both primary and secondary network configurations on pods.
- Virtual routing and forwarding (VRF) is a supported capability for network segmentation.
- Understanding the distinction between primary and secondary networks is fundamental to OpenShift networking questions.
- Multiple network interfaces are managed through NetworkAttachmentDefinitions and the Multus CNI plugin.
- This topic falls under the broader "Networking" domain of OpenShift administration and is commonly tested in certification exams (EX280/EX380).

