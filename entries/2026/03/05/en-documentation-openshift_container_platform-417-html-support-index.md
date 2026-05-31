---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/index
source: sources/en-documentation-openshift_container_platform-417-html-support-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:05

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Support section. It covers how to get support from Red Hat, remote health monitoring via Telemetry and the Insights Operator, and the benefits of remote health monitoring.

## Key Concepts
- **Red Hat Support** — Red Hat provides official support channels for OpenShift Container Platform customers
- **Telemetry** — Remote health monitoring system that collects anonymized cluster data and sends it to Red Hat
- **Insights Operator** — An operator that gathers configuration and component health data, enabling Red Hat to provide proactive recommendations
- **Remote Health Monitoring** — The combination of Telemetry and Insights Operator that allows Red Hat to monitor cluster health and offer support benefits

## Commands and Syntax
No specific commands provided on this index page. The subsections (Telemetry, Insights Operator) contain detailed configuration and commands.

## Relationships
- **Telemetry** and **Insights Operator** are the two mechanisms that implement remote health monitoring
- Relates to **cluster administration** — administrators decide whether to opt in/out of remote health monitoring
- Connects to **Operator framework** — the Insights Operator is a core platform operator managed by the Cluster Version Operator (CVO)
- Relates to **Red Hat Insights** (console.redhat.com) — where health check results and recommendations are surfaced
- Connects to **disconnected/restricted clusters** — which may have limited or no remote health monitoring capability

## Exam-Relevant Points
- Telemetry and the Insights Operator are the two components of remote health monitoring in OpenShift
- Remote health monitoring sends data to Red Hat to enable proactive support and recommendations
- Understanding the distinction between Telemetry (usage/health metrics) and Insights Operator (configuration analysis and recommendations) is important
- This applies to OCP version 4.17 (and the support model is consistent across 4.x versions)

