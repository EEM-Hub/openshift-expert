---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/kubernetes_nmstate
source: sources/en-documentation-openshift_container_platform-421-html-kubernetes_nmstate.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:47

## Overview
Kubernetes NMState is a feature in OpenShift Container Platform that allows administrators to observe, update, and troubleshoot node network state and configuration declaratively. It provides a Kubernetes-native way to manage host networking on cluster nodes using the NMState library.

## Key Concepts
- **Kubernetes NMState** — An operator/tool that brings declarative node network management to OpenShift clusters
- **Node network state** — The observed (current) network configuration of each node in the cluster
- **Node network configuration** — The desired network configuration that can be applied declaratively to nodes
- **Declarative management** — Network configurations are expressed as Kubernetes custom resources rather than imperative commands
- Available in OpenShift Container Platform 4.x (documented through 4.21)

## Commands and Syntax
*(The source page is the top-level landing page and does not include specific commands or configuration syntax — these are in sub-pages covering NodeNetworkState, NodeNetworkConfigurationPolicy, and NodeNetworkConfigurationEnactment CRDs.)*

Typical resource types used with NMState:
- `NodeNetworkState` (NNS) — read-only, reports current node network state
- `NodeNetworkConfigurationPolicy` (NNCP) — desired network configuration applied across matching nodes
- `NodeNetworkConfigurationEnactment` (NNCE) — tracks per-node application status of a policy

## Relationships
- **Kubernetes NMState Operator** — must be installed to use NMState features (Operator Lifecycle Manager)
- **Node networking** — directly manages interfaces, bridges, bonds, VLANs, and routes on cluster nodes
- **OpenShift networking / OVN-Kubernetes** — NMState manages host-level networking underneath the cluster network plugin
- **Machine Config Operator (MCO)** — alternative (less dynamic) approach to node network configuration
- **SR-IOV and bonding** — NMState can configure advanced network topologies used with these features

## Exam-Relevant Points
- Kubernetes NMState is the supported declarative method for managing node network configuration in OpenShift
- Know the three core CRDs: **NodeNetworkState**, **NodeNetworkConfigurationPolicy**, **NodeNetworkConfigurationEnactment**
- NMState requires installing the **Kubernetes NMState Operator** before use
- It can be used to observe current network state (read) and apply desired state (write)
- Troubleshooting node networking issues is a documented use case — expect questions on inspecting `NodeNetworkState` resources

