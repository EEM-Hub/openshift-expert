---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability
source: sources/en-documentation-openshift_container_platform-417-html-network_observability.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:38

## Overview
Network Observability in OpenShift Container Platform 4.17 provides capabilities to observe and analyze network traffic flows across clusters using the Network Observability Operator. This is a top-level documentation section covering the configuration and usage of the operator.

## Key Concepts
- **Network Observability Operator** — a dedicated operator for monitoring and analyzing network traffic flows in OpenShift clusters
- Network Observability is an operator-based feature (installed via OLM, not built-in by default)
- Focuses on **network traffic flows** — capturing, storing, and visualizing flow data (source, destination, protocols, bytes, packets)
- Provides visibility into pod-to-pod, node-to-node, and external traffic patterns
- Uses eBPF-based agents for flow collection (lightweight, kernel-level packet observation)
- Flows are typically stored via Loki for querying and visualization
- Integrates with the OpenShift web console to provide traffic flow tables, topology views, and dashboards

## Commands and Syntax
This is a landing page; specific commands are covered in sub-pages. General workflow:
1. Install the Network Observability Operator from OperatorHub
2. Create a `FlowCollector` custom resource to configure flow collection
3. Access network traffic data through the OpenShift console under **Observe → Network Traffic**

## Relationships
- **Operators / OLM** — installed and managed as an operator
- **Loki Operator** — commonly used as the flow storage backend
- **OpenShift Console** — provides the UI for viewing network flows and topology
- **OVN-Kubernetes / OpenShift SDN** — the underlying CNI plugins whose traffic is observed
- **Cluster Network Operator (CNO)** — manages the network plugin that Network Observability monitors
- **Monitoring / Observability** — complements metrics (Prometheus) and logging (cluster logging) with network-specific flow data

## Exam-Relevant Points
- Network Observability is provided by a **separate operator** that must be installed (not enabled by default)
- The operator uses **eBPF** technology for efficient flow collection at the kernel level
- The `FlowCollector` CR is the primary configuration object
- Loki is the **recommended storage backend** for flow logs
- Network Observability surfaces data in the OpenShift console under the **Observe** section
- This feature helps with **troubleshooting connectivity issues**, **security auditing**, and **capacity planning**
- Available from OpenShift 4.12+ (with improvements in later versions)

