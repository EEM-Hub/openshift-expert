---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/power_monitoring
source: sources/en-documentation-openshift_container_platform-417-html-power_monitoring.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:27

## Overview
Power Monitoring is an OpenShift Container Platform feature that allows administrators to monitor power consumption of various hardware components (such as CPU and DRAM) at the container level across a cluster. It is available in OCP 4.17.

## Key Concepts
- **Power Monitoring** tracks energy consumption per container in an OCP cluster
- Monitors specific hardware components: **CPU** and **DRAM**
- Operates at the **container level**, not just node or pod level
- This is a dedicated feature area within OCP (has its own documentation section)

## Commands and Syntax
*(The landing page does not include specific commands or configuration syntax — those are in sub-pages.)*

## Relationships
- Falls under **cluster observability/monitoring** capabilities in OCP
- Related to **Kepler** (Kubernetes Efficient Power Level Exporter), the upstream project that powers this feature
- Connects to **Prometheus/metrics** stack for collecting and exposing power data
- Relevant to **sustainability and resource optimization** workflows
- Installed and managed via an **Operator** (Power Monitoring Operator)

## Exam-Relevant Points
- Power monitoring tracks power consumption at the **container** granularity
- The monitored components include **CPU and DRAM**
- This is a distinct feature area in OCP 4.17 (not part of the general cluster monitoring stack)
- Understanding that power monitoring exists as an optional, operator-installed capability is key

