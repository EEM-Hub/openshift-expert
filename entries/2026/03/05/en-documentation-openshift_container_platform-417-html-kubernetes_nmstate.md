---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/kubernetes_nmstate
source: sources/en-documentation-openshift_container_platform-417-html-kubernetes_nmstate.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:58

## Overview
Kubernetes NMState is a feature in OpenShift Container Platform that allows administrators to observe, update, and troubleshoot node network state and configuration declaratively using Kubernetes-native resources. It provides a way to manage host networking on cluster nodes through the NMState framework.

## Key Concepts
- **Kubernetes NMState** — an operator/framework for managing node-level network configuration declaratively within OpenShift
- Enables **observing** current network state on nodes (interfaces, routes, DNS)
- Enables **updating** network configuration (bonding, VLANs, bridges, static IPs) through desired-state declarations
- Enables **troubleshooting** node network issues from within the Kubernetes API
- Available in OpenShift Container Platform 4.17 (and other 4.x versions)

## Commands and Syntax
_(The index page does not include specific commands or configuration syntax — detailed content is in sub-pages covering NodeNetworkState, NodeNetworkConfigurationPolicy, and NodeNetworkConfigurationEnactment resources.)_

## Relationships
- **NMState Operator** — must be installed to enable Kubernetes NMState functionality
- **NodeNetworkState (NNS)** — CR that reports observed network state per node
- **NodeNetworkConfigurationPolicy (NNCP)** — CR used to declare desired network configuration across nodes
- **NodeNetworkConfigurationEnactment (NNCE)** — CR that tracks per-node application status of an NNCP
- Relates to **OpenShift Networking** (OVN-Kubernetes, bridge mappings, secondary networks)
- Connects to **Machine Config Operator** concepts (node-level configuration management)

## Exam-Relevant Points
- Kubernetes NMState is the supported method for declarative host network configuration on OpenShift nodes
- Three key custom resources: **NodeNetworkState**, **NodeNetworkConfigurationPolicy**, **NodeNetworkConfigurationEnactment**
- The NMState Operator must be installed before using these features
- Use cases include configuring Linux bridges, bonds, VLANs, and static IP addresses on cluster nodes

