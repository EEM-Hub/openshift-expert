---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/observability_overview
source: sources/en-documentation-openshift_container_platform-421-html-observability_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:51

## Overview
The Observability overview page introduces Red Hat OpenShift Observability, a set of capabilities in OpenShift Container Platform 4.21 that provides real-time visibility, monitoring, and analysis of system metrics, logs, traces, and events to help diagnose and troubleshoot issues proactively.

## Key Concepts
- **Red Hat OpenShift Observability** is the umbrella term for all monitoring/observability features in OpenShift
- Four pillars of observability are identified: **metrics**, **logs**, **traces**, and **events**
- The goal is **proactive** issue detection — diagnosing problems *before* they impact systems or applications
- Observability is a top-level concern in OpenShift, with its own documentation section

## Commands and Syntax
No commands or configuration syntax are provided on this landing page.

## Relationships
- Observability is a parent topic that encompasses:
  - **Monitoring** (metrics collection, alerting, Prometheus/Thanos stack)
  - **Logging** (cluster logging, log forwarding, OpenShift Logging subsystem)
  - **Distributed tracing** (Jaeger/Tempo-based trace collection)
  - **Network observability** (flow-based network traffic analysis)
- Connects to **cluster administration** (operators need observability to manage clusters)
- Relates to **alerting and notification** systems
- Underpins **troubleshooting** workflows across the platform

## Exam-Relevant Points
- Know the four pillars of OpenShift Observability: **metrics, logs, traces, events**
- Understand that OpenShift Observability is about **real-time visibility** and **proactive diagnostics**
- This is a high-level organizational concept — exam questions may test which sub-features fall under the observability umbrella

