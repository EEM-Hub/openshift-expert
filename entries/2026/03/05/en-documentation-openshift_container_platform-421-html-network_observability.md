---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/network_observability
source: sources/en-documentation-openshift_container_platform-421-html-network_observability.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:50

## Overview
Network Observability in OpenShift Container Platform 4.21 provides the ability to observe and analyze network traffic flows within clusters using the Network Observability Operator. This is the top-level landing page for the Network Observability documentation section.

## Key Concepts
- **Network Observability Operator** — an operator that must be installed and configured to enable network traffic flow observation and analysis in OpenShift clusters
- Network Observability focuses on **network traffic flows**, not just connectivity or reachability
- This is an **Operator-based** feature, following the standard OLM lifecycle (install, configure, upgrade)
- Available starting in OpenShift 4.x and documented through 4.21

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Subpages cover:
- Installing the Network Observability Operator
- Configuring the `FlowCollector` custom resource
- Observing network traffic via the OpenShift console
- Querying and filtering flow data

## Relationships
- **OperatorHub / OLM** — the Network Observability Operator is installed via Operator Lifecycle Manager
- **eBPF** — the operator uses eBPF agents on nodes to capture flow data
- **Loki** — flow logs are typically stored in a Loki instance for querying
- **OpenShift Console** — provides a Network Traffic dashboard for visualization
- **Cluster Networking** — observability complements CNI plugins (OVN-Kubernetes, OpenShift SDN) by providing visibility into traffic patterns
- **Kafka** (optional) — can be used as an intermediate message broker for flow data

## Exam-Relevant Points
- The Network Observability Operator is a **separate installation** — it is not enabled by default
- It is used to **observe and analyze network traffic flows**, not to configure or enforce network policies
- The operator requires supporting infrastructure (Loki for storage, optionally Kafka for streaming)
- Understanding the distinction between **network policy enforcement** (CNI/NetworkPolicy resources) and **network observability** (passive monitoring/analysis) is important

