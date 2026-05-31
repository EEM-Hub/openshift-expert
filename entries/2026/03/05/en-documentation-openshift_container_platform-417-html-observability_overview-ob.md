---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/observability_overview/observability-overview
source: sources/en-documentation-openshift_container_platform-417-html-observability_overview-ob.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:03

## Overview
Red Hat OpenShift Observability provides real-time visibility, monitoring, and analysis of system metrics, logs, traces, and events across OpenShift Container Platform. It connects open-source observability tools into a unified solution with six core components: Monitoring, Logging, Distributed Tracing, Red Hat build of OpenTelemetry, Network Observability, and Power Monitoring.

## Key Concepts
- **Observability** in OCP encompasses collecting, storing, delivering, analyzing, and visualizing operational data
- **Monitoring** is the only observability component deployed **by default** in every OCP installation; all others must be installed separately
- **Cluster Monitoring Operator (CMO)** deploys and manages the monitoring stack (Prometheus, Alertmanager, Thanos Querier, Telemeter Client)
- **Telemeter Client** sends a subset of platform Prometheus data to Red Hat for Remote Health Monitoring
- **Logging** (5.7+) supports LokiStack-based customized alerts and recorded metrics
- **Distributed tracing** uses Tempo architecture for storing/visualizing requests across microservices
- **Red Hat build of OpenTelemetry** provides vendor-neutral instrumentation using open standards (APIs/conventions) with open-source backends (Tempo, Prometheus) or commercial ones
- **Network Observability Operator** creates and stores network flows viewable in the OCP console
- **Power Monitoring Operator** tracks power consumption metrics (CPU, DRAM) at the container level per namespace
- All observability components **except monitoring** have their own release cycles, separate from core OCP releases

## Commands and Syntax
No CLI commands are introduced on this overview page. Components are managed via their respective Operators.

## Relationships
- **Monitoring → Prometheus, Alertmanager, Thanos Querier** — core stack components
- **Monitoring → Remote Health Monitoring** — via Telemeter Client sending data to Red Hat
- **Logging → LokiStack** — log storage and alerting backend (5.7+)
- **Distributed Tracing → Tempo** — trace storage backend
- **OpenTelemetry → Tempo, Prometheus** — can export to these backends
- **Network Observability → Network Observability Operator** — flow collection and visualization
- **Power Monitoring → Power Monitoring Operator** — energy metrics collection
- **All components → Operators** — each installed/managed by its own Operator with independent lifecycle (except monitoring, which is part of core OCP)

## Exam-Relevant Points
- Monitoring is deployed **by default**; other observability components are **not**
- The **Cluster Monitoring Operator (CMO)** manages the monitoring stack
- The monitoring stack includes **Prometheus, Alertmanager, Thanos Querier, and Telemeter Client**
- Observability components (except monitoring) follow **separate release cycles** from OCP — check the OpenShift Operator Life Cycles page for compatibility
- There are **six** observability components: Monitoring, Logging, Distributed Tracing, OpenTelemetry, Network Observability, Power Monitoring
- LokiStack-based alerts/metrics require **Logging 5.7+**
- Power monitoring measures at the **container level** and reports per **namespace**

