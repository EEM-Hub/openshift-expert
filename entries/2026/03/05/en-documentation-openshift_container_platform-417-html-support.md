---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support
source: sources/en-documentation-openshift_container_platform-417-html-support.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:07

## Overview
This page introduces the Support section of OpenShift Container Platform 4.17 documentation, covering how to get support from Red Hat, remote health monitoring via Telemetry and the Insights Operator, and the benefits of remote health monitoring.

## Key Concepts
- **Red Hat Support** — Official support channel for OpenShift Container Platform issues
- **Telemetry** — Remote health monitoring system that sends cluster data to Red Hat
- **Insights Operator** — An operator that collects and reports cluster health data to Red Hat for proactive issue detection
- **Remote Health Monitoring** — Umbrella term for Telemetry and Insights Operator capabilities; provides benefits like proactive alerting and recommendations

## Commands and Syntax
*(This landing page does not include specific commands; sub-pages cover detailed procedures.)*

## Relationships
- **Telemetry & Insights Operator** are components of the cluster's monitoring stack and relate to the **Monitoring** documentation
- **Insights Operator** connects to the **Operator Framework** — it runs as a built-in cluster operator
- Support workflows tie into **must-gather** tooling for collecting diagnostic data
- Remote health monitoring relates to **cluster administration** and **subscription/entitlement** management (connected clusters)

## Exam-Relevant Points
- Telemetry and the Insights Operator are the two mechanisms for remote health monitoring in OpenShift
- Remote health monitoring is enabled by default in connected clusters
- Understanding the distinction between Telemetry (metrics/usage data) and Insights Operator (configuration analysis and recommendations) is important
- Know that Red Hat uses remote health data to proactively identify issues and provide recommendations via the Hybrid Cloud Console (console.redhat.com)

