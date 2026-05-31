---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/power_monitoring/index
source: sources/en-documentation-openshift_container_platform-417-html-power_monitoring-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:26

## Overview
Power Monitoring is an OpenShift Container Platform feature that enables administrators to monitor power consumption of various hardware components—specifically CPU and DRAM—at the container level across an OCP cluster. It is available in OCP 4.17.

## Key Concepts
- **Power Monitoring** tracks energy consumption per container in an OCP cluster
- Monitors specific hardware components: **CPU** and **DRAM**
- Operates at the **container granularity** — not just node-level
- This is a dedicated subsystem within OCP (has its own documentation section)
- Backed by **Kepler** (Kubernetes-based Efficient Power Level Exporter) under the hood

## Commands and Syntax
- No specific commands provided on this landing page; the feature involves configuring a power monitoring operator/stack within OCP

## Relationships
- **Monitoring stack**: Power monitoring integrates with OCP's broader monitoring and observability infrastructure
- **Operators**: Deployed and managed via the Power Monitoring Operator
- **Sustainability/capacity planning**: Feeds into decisions about workload placement, energy efficiency, and infrastructure right-sizing
- **Metrics**: Exposes Prometheus-compatible metrics for CPU and DRAM power draw per container

## Exam-Relevant Points
- Power monitoring tracks **CPU and DRAM** power consumption (these are the two specific components called out)
- Monitoring is **per-container**, not just per-node or per-pod
- This is a distinct feature area in OCP 4.17 with its own configuration workflow
- Available starting in OCP 4.14+ (Technology Preview), becoming more mature in later versions

