---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks/index
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:21

## Overview
The "Multiple networks" section of OpenShift Container Platform 4.17 documentation covers how to configure and manage multiple network interfaces and virtual routing in an OpenShift cluster. This includes setting up and managing both primary and secondary networks, as well as virtual routing and forwarding (VRF).

## Key Concepts
- **Multiple network interfaces**: OpenShift pods can be attached to more than one network interface, beyond the default cluster network.
- **Primary networks**: The main cluster network used for pod-to-pod and pod-to-service communication.
- **Secondary networks**: Additional networks that can be attached to pods for specialized traffic (e.g., storage, management, or external-facing traffic).
- **Virtual Routing and Forwarding (VRF)**: A technique that allows multiple independent routing tables to coexist on the same node, enabling network segmentation and isolation.

## Commands and Syntax
- This is a top-level index page; specific commands and configuration syntax are contained in sub-pages covering individual topics (e.g., creating additional networks, configuring VRF, attaching pods to secondary networks).

## Relationships
- **CNI plugins**: Secondary networks are typically managed via CNI (Container Network Interface) plugins such as Multus, which acts as a meta-plugin to attach multiple network interfaces to pods.
- **NetworkAttachmentDefinition (NAD)**: Custom resources used to define secondary network configurations that pods can reference.
- **Pod networking**: Relates to core pod networking, network policies, and how traffic is routed within and outside the cluster.
- **Node networking**: VRF and multiple interfaces tie into node-level network configuration and the underlying host networking stack.
- **Operator management**: Network configurations are typically managed through the Cluster Network Operator and related operators.

## Exam-Relevant Points
- OpenShift supports attaching **multiple network interfaces** to pods via secondary networks.
- **Multus CNI** is the meta-plugin that enables multiple network attachments in OpenShift.
- **VRF (Virtual Routing and Forwarding)** can be used to provide network isolation at the routing level on cluster nodes.
- Understanding the distinction between **primary** and **secondary** networks is fundamental — the primary network handles default cluster communication, while secondary networks serve specialized use cases.
- **NetworkAttachmentDefinition** is the CRD used to define and configure secondary network attachments for pods.

