---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/observability_overview/index
source: sources/en-documentation-openshift_container_platform-417-html-observability_overview-in.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:02

## Overview
The Observability overview page introduces Red Hat OpenShift Observability as the umbrella capability in OpenShift Container Platform 4.17 that provides real-time visibility, monitoring, and analysis of system metrics, logs, traces, and events to help diagnose and troubleshoot issues proactively.

## Key Concepts
- **Red Hat OpenShift Observability** is the unified observability framework for OpenShift Container Platform
- Covers four pillars of observability: **metrics**, **logs**, **traces**, and **events**
- Purpose: provide **real-time visibility** and enable **proactive troubleshooting** before issues impact systems or applications
- This is a top-level documentation section, serving as an entry point to more detailed observability topics

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page.

## Relationships
- **Monitoring**: Observability encompasses the cluster monitoring stack (Prometheus, Alertmanager, Thanos, Grafana)
- **Logging**: Connects to the OpenShift Logging subsystem (cluster logging operator, log forwarding)
- **Distributed Tracing**: Relates to OpenShift distributed tracing platform (Jaeger, OpenTelemetry)
- **Alerting**: Tied to alerting rules and alert routing configuration
- **Metrics**: Underpinned by Prometheus metrics collection and custom metrics via ServiceMonitor/PodMonitor resources

## Exam-Relevant Points
- OpenShift Observability covers **four signal types**: metrics, logs, traces, and events
- The primary goal is **proactive issue detection** — diagnosing problems before they impact systems
- Observability is a distinct, top-level concern in OpenShift architecture (not buried under another subsystem)
- Know that observability in OpenShift is provided as an integrated platform capability, not a bolt-on

