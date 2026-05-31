---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_observability/1
source: sources/en-documentation-red_hat_openshift_observability-1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:08

## Overview
Red Hat OpenShift Observability is an umbrella product (version 1) that encompasses the full suite of monitoring, logging, tracing, and network observability tools available for OpenShift Container Platform. It serves as a documentation hub linking to the individual observability components rather than providing deep technical content itself.

## Key Concepts
- **Observability** in OpenShift is not a single tool but a collection of integrated components covering metrics, logs, traces, and network flows.
- **Cluster Observability Operator (COO)** — a dedicated operator for configuring and managing observability features on OCP 4.20+.
- **Monitoring stack** — the built-in Prometheus-based monitoring included with OCP.
- **Network Observability Operator** — provides visibility into network traffic and flows.
- **Red Hat OpenShift Logging** — a separate product/operator for log collection and forwarding.
- **Red Hat build of OpenTelemetry** — Red Hat's supported distribution of OpenTelemetry for collecting telemetry data.
- **Distributed Tracing** — operator-based distributed tracing (Jaeger/Tempo lineage).
- **Red Hat Insights for OpenShift** — SaaS-based cluster health and recommendation service.
- **Power monitoring** — currently **Technical Preview**; measures energy consumption of workloads.
- Compatibility between observability components and OCP versions must be verified via the **LifeCycle page** (platform-agnostic operator support policy).

## Commands and Syntax
This page is a navigational index — no specific commands or configuration syntax are provided. Each linked sub-topic contains its own procedures.

## Relationships
- **Cluster Observability Operator** is the central operator tying many of these components together on-cluster.
- **Monitoring** (Prometheus/Alertmanager) feeds into **Red Hat Insights** and can be extended by **OpenTelemetry**.
- **Distributed Tracing** and **OpenTelemetry** are complementary — OTel collectors can feed trace backends.
- **Network Observability** is a separate operator but surfaces data in the same OCP console observability views.
- **Red Hat Advanced Cluster Management (ACM) Observability** extends single-cluster observability to multi-cluster fleet management.
- **Red Hat OpenStack Observability** shows the pattern is shared across Red Hat's infrastructure products.
- **Logging** is maintained as a separate product (`Red Hat OpenShift Logging`) with its own release cycle.

## Exam-Relevant Points
- Know the **seven observability tools**: Monitoring, Network Observability, Logging, OpenTelemetry, Distributed Tracing, Insights, and Power Monitoring.
- **Power monitoring is Technical Preview** — not supported for production use.
- The **Cluster Observability Operator** is the operator to know for managing observability configuration.
- Observability component compatibility is checked via the **operator lifecycle/support policy page**, not the OCP release notes.
- Logging is a **separate product** (`Red Hat OpenShift Logging`), not bundled directly under OCP docs.
- ACM Observability is a **related but distinct** capability for multi-cluster scenarios.

