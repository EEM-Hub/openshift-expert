---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/observability_overview
source: sources/en-documentation-openshift_container_platform-417-html-observability_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:03

## Overview
The Observability overview page introduces Red Hat OpenShift Observability, a set of capabilities in OpenShift Container Platform 4.17 that provides real-time visibility, monitoring, and analysis of system metrics, logs, traces, and events to help diagnose and troubleshoot issues proactively.

## Key Concepts
- **Red Hat OpenShift Observability** is the umbrella term for all monitoring, logging, tracing, and event analysis capabilities in OpenShift
- Four pillars of observability: **metrics**, **logs**, **traces**, and **events**
- Goal is **proactive troubleshooting** — detecting and diagnosing issues before they impact systems or applications
- Observability is a top-level concern in OpenShift, not an add-on

## Commands and Syntax
No commands or configuration syntax provided on this landing page.

## Relationships
- **Monitoring** (cluster monitoring stack, Prometheus, Alertmanager, Thanos) — the metrics pillar
- **Logging** (cluster logging, OpenShift Logging operator, Loki/Elasticsearch) — the logs pillar
- **Distributed tracing** (Tempo, Jaeger) — the traces pillar
- **Network observability** (Network Observability Operator, eBPF) — network-specific metrics and flows
- Connects to **alerting** and **notification** systems for incident response
- Underpins **troubleshooting** workflows across the platform

## Exam-Relevant Points
- OpenShift Observability covers four signal types: **metrics, logs, traces, and events**
- Observability is described as providing **real-time visibility** — emphasizing it is not batch/delayed
- The purpose is **proactive** issue detection (before impact), not just reactive debugging
- This is a platform-level capability built into OpenShift Container Platform, not a third-party integration

