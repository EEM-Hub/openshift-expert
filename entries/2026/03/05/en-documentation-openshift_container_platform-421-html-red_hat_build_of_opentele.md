---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/red_hat_build_of_opentelemetry
source: sources/en-documentation-openshift_container_platform-421-html-red_hat_build_of_opentele.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:55

## Overview
The Red Hat build of OpenTelemetry provides a supported distribution of the open source OpenTelemetry project for OpenShift Container Platform (4.21). It enables collection of unified, standardized, and vendor-neutral telemetry data (traces, metrics, logs) for cloud-native applications running on OpenShift.

## Key Concepts
- **OpenTelemetry** — An open source observability framework for generating, collecting, and exporting telemetry data (traces, metrics, logs) in a vendor-neutral format.
- **Red Hat build of OpenTelemetry** — Red Hat's supported distribution of the upstream OpenTelemetry project, tested and certified for OpenShift.
- **Vendor-neutral telemetry** — Data collection that is not tied to a specific observability backend, allowing flexibility in choosing storage and analysis tools.
- **Unified data collection** — A single framework to collect traces, metrics, and logs rather than using separate tools for each signal type.

## Commands and Syntax
The landing page does not include specific commands or configuration syntax. Detailed configuration is covered in sub-pages of this documentation section.

## Relationships
- **Observability stack** — Works alongside other OpenShift observability components: cluster monitoring (Prometheus/Thanos), cluster logging, and distributed tracing (Tempo, Jaeger).
- **Red Hat build of Tempo** — A common backend for storing traces collected by OpenTelemetry.
- **OpenTelemetry Collector** — The core component deployed via an Operator that receives, processes, and exports telemetry data.
- **OperatorHub** — The Red Hat build of OpenTelemetry is installed via an Operator from OperatorHub.

## Exam-Relevant Points
- OpenTelemetry is the **vendor-neutral, open standard** for telemetry collection in OpenShift — distinguish it from proprietary or single-signal tools.
- Red Hat build of OpenTelemetry collects **three signal types**: traces, metrics, and logs.
- It is a **separate Operator** from the cluster monitoring stack and distributed tracing platform Operator.
- Available starting in OpenShift 4.x and documented through **4.21**.

