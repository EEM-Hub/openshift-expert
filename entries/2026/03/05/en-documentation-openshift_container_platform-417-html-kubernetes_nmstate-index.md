---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/kubernetes_nmstate/index
source: sources/en-documentation-openshift_container_platform-417-html-kubernetes_nmstate-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:57

## Overview
Kubernetes NMState is an OpenShift Container Platform feature that allows administrators to observe, update, and troubleshoot node network state and configuration declaratively using Kubernetes-native resources. It provides a way to manage host networking on cluster nodes through the NMState framework integrated into the Kubernetes/OpenShift API.

## Key Concepts
- **Kubernetes NMState** — an operator/controller that bridges NMState (a declarative network manager) into the Kubernetes API, enabling node-level network configuration as custom resources.
- Covers three core operations: **observing** (reading current network state), **updating** (applying desired network configuration), and **troubleshooting** node network configurations.
- Operates at the **node level** — configures the host networking stack on individual OpenShift nodes (interfaces, bonds, VLANs, bridges, routes, DNS, etc.).
- Available in OpenShift Container Platform **4.17** (and other 4.x versions).
- Typically involves three primary CRDs:
  - **NodeNetworkState (NNS)** — reports the current network state of each node (read-only).
  - **NodeNetworkConfigurationPolicy (NNCP)** — declares desired network configuration to be applied across matching nodes.
  - **NodeNetworkConfigurationEnactment (NNCE)** — tracks the application status of a policy on each node.

## Commands and Syntax
*(The source page is a landing page; specific commands would include):*
- `oc get nns` — list NodeNetworkState objects to observe current node network state.
- `oc get nncp` — list NodeNetworkConfigurationPolicy objects.
- `oc get nnce` — list enactments showing per-node policy application status.
- NMState Operator is installed via OperatorHub in the OpenShift web console or via CLI subscription resources.

## Relationships
- **NMState Operator** — must be installed from OperatorHub before Kubernetes NMState resources can be used.
- **Node networking** — directly manages Linux networking primitives (bridges, bonds, VLANs, static IPs, routes) on cluster nodes.
- **OpenShift Networking / OVN-Kubernetes** — NMState manages the underlying host network that the cluster SDN runs on top of.
- **Machine Config Operator (MCO)** — an alternative (less dynamic) way to configure node networking; NMState provides a more declarative, reconcilable approach.
- **MetalLB / Bare metal deployments** — NMState is especially relevant for bare-metal and on-prem clusters where node network configuration must be managed explicitly.

## Exam-Relevant Points
- Kubernetes NMState uses three key custom resources: **NodeNetworkState**, **NodeNetworkConfigurationPolicy**, and **NodeNetworkConfigurationEnactment**.
- The NMState Operator must be **installed separately** (it is not enabled by default).
- NodeNetworkState is **read-only** and automatically created per node — it reports current network configuration.
- NodeNetworkConfigurationPolicy is the resource administrators **create to apply** desired network state.
- NodeNetworkConfigurationEnactment shows **per-node status** of policy application (success/failure).
- NMState enables declarative management of host networking without requiring SSH access to nodes or MachineConfig changes.

