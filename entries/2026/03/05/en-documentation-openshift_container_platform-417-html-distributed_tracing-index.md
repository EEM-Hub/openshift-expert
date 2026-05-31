---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/distributed_tracing/index
source: sources/en-documentation-openshift_container_platform-417-html-distributed_tracing-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:00

## Overview
Distributed tracing in OpenShift Container Platform 4.17 provides capabilities to store, analyze, and visualize transactions as they pass through microservices in distributed systems. This is the top-level landing page for the distributed tracing documentation section.

## Key Concepts
- **Distributed tracing** tracks requests as they flow across multiple microservices, helping operators understand latency, dependencies, and failure points
- OpenShift distributed tracing is built on open-source projects — historically **Jaeger** (now deprecated in favor of **Tempo**) and the **OpenTelemetry** collector
- Two main components in the OpenShift ecosystem:
  - **Red Hat build of OpenTelemetry** — for collecting and forwarding trace data
  - **Red Hat distributed tracing platform (Tempo)** — for storing and querying traces
- Tracing captures **spans** (units of work) that are grouped into **traces** (end-to-end request paths)

## Commands and Syntax
The landing page itself contains no commands; configuration and installation details are in sub-pages covering:
- Installing the distributed tracing platform Operator
- Configuring the OpenTelemetry Collector
- Deploying TempoStack or TempoMonolithic instances
- Instrumenting applications to emit traces

## Relationships
- **Observability stack**: Distributed tracing complements **monitoring** (metrics) and **logging** — together they form the three pillars of observability
- **Operators**: Distributed tracing components are installed and managed via OLM Operators (OpenTelemetry Operator, Tempo Operator)
- **Service Mesh**: Historically tightly coupled with OpenShift Service Mesh (Istio-based); Service Mesh can auto-inject sidecar proxies that generate trace spans
- **Networking**: Traces help diagnose issues visible through Routes, Services, and Ingress

## Exam-Relevant Points
- Distributed tracing is used to **store, analyze, and visualize microservices transactions** in distributed systems
- Know the distinction between the **OpenTelemetry Collector** (data collection/export) and the **tracing platform** (storage/query — Tempo)
- Jaeger has been deprecated in favor of Tempo in recent OCP versions
- Distributed tracing is operator-managed and follows the standard OLM installation pattern
- Understanding the three observability pillars (metrics, logs, traces) and how distributed tracing fits is commonly tested

