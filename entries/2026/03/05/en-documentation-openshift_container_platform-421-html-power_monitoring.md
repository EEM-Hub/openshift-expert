---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/power_monitoring
source: sources/en-documentation-openshift_container_platform-421-html-power_monitoring.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:54

## Overview
Power Monitoring is an OpenShift Container Platform feature that allows administrators to monitor power consumption of various hardware components (such as CPU and DRAM) at the container level across a cluster. This is the landing page for the Power Monitoring documentation section in OCP 4.21.

## Key Concepts
- **Power Monitoring** — an OCP capability for tracking energy consumption per container
- Monitors specific hardware components: **CPU** and **DRAM**
- Operates at the **container level**, meaning power usage can be attributed to individual workloads
- Available as a configurable feature in OCP (not enabled by default — requires setup)

## Commands and Syntax
*(The landing page does not include specific commands or configuration syntax; these would be in the sub-pages covering installation and configuration.)*

## Relationships
- **Monitoring and Observability** — Power monitoring extends OCP's broader monitoring stack
- **Kepler (Kubernetes-based Efficient Power Level Exporter)** — the underlying technology that typically powers this feature, exporting power metrics as Prometheus metrics
- **Prometheus / Cluster Monitoring** — power metrics are typically scraped and stored via the in-cluster monitoring stack
- **Sustainability / Green IT** — supports organizational goals around energy efficiency and carbon footprint tracking

## Exam-Relevant Points
- Power monitoring tracks **CPU and DRAM** power consumption at the **container** granularity
- It is a feature that must be **configured** (not available out-of-the-box)
- Understanding that OCP provides container-level power observability is a differentiating platform capability

