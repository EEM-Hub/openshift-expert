---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/support
source: sources/en-documentation-openshift_container_platform-421-html-support.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:58

## Overview
This page introduces the Support section of OpenShift Container Platform 4.21 documentation, covering how to get support from Red Hat, remote health monitoring via Telemetry and the Insights Operator, and the benefits of remote health monitoring.

## Key Concepts
- **Red Hat Support** — Official support channel for OpenShift Container Platform issues
- **Telemetry** — Remote health monitoring system that collects cluster data and sends it to Red Hat
- **Insights Operator** — An operator that gathers anonymized cluster configuration and status data for Red Hat Insights analysis
- **Remote Health Monitoring** — Umbrella term for Telemetry and Insights Operator capabilities; provides proactive issue detection and resolution recommendations

## Commands and Syntax
_(This index page does not contain specific commands; sub-pages cover operational details.)_

## Relationships
- **Telemetry & Insights Operator** are components of the cluster monitoring stack
- **Insights Operator** relates to the broader Operator framework in OpenShift
- **Remote health monitoring** connects to cluster administration and lifecycle management
- **Support workflows** tie into `oc adm must-gather` for collecting diagnostic data and submitting support cases

## Exam-Relevant Points
- Telemetry and the Insights Operator are **enabled by default** in connected OpenShift clusters
- Remote health monitoring provides **proactive alerting** about cluster issues before they become critical
- Understanding the distinction between **Telemetry** (metrics/usage data) and **Insights Operator** (configuration analysis with actionable recommendations) is important
- Candidates should know how to access support and gather diagnostic information for troubleshooting

