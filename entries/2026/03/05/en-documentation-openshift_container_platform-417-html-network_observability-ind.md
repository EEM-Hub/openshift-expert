---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/index
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-ind.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:35

## Overview
Network Observability in OpenShift Container Platform 4.17 is powered by the Network Observability Operator, which provides the ability to observe and analyze network traffic flows within OpenShift clusters. This is the top-level landing page for the Network Observability documentation section.

## Key Concepts
- **Network Observability Operator** — a dedicated operator for monitoring and analyzing network traffic flows in OpenShift clusters
- Network Observability is an operator-based feature (installed and configured via the Operator lifecycle)
- Focuses on **network traffic flows** as the primary unit of observation
- Available as a distinct documentation section starting in OCP 4.x

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Detailed configuration and usage would be found in the sub-pages covering:
- Operator installation
- FlowCollector custom resource configuration
- Network traffic flow analysis

## Relationships
- **Operator Framework** — Network Observability is delivered as an Operator, tying into OLM (Operator Lifecycle Manager)
- **Cluster Networking** — observes the underlying network layer (OVN-Kubernetes, OpenShiftSDN, etc.)
- **Monitoring/Observability stack** — complements Prometheus metrics, cluster logging, and distributed tracing
- **Console integration** — likely provides dashboards and topology views in the OpenShift web console

## Exam-Relevant Points
- Network Observability is provided by a **dedicated Operator** (the Network Observability Operator), not built into the core platform
- Its primary function is to **observe and analyze network traffic flows**
- It is a cluster-level capability (not namespace-scoped observation only)
- Know that this is an **optional, installable component** — not enabled by default

