---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring
source: sources/en-documentation-openshift_container_platform-417-html-monitoring.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:16

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Monitoring documentation section. It introduces the monitoring stack, which provides metrics and customized alerts to track the health and performance of applications running on OpenShift Container Platform clusters.

## Key Concepts
- **Monitoring stack**: A built-in, pre-configured set of components for cluster and application monitoring
- **Metrics**: Quantitative measurements of cluster and application health/performance
- **Customized alerts**: User-configurable notifications triggered by metric conditions
- The monitoring stack is configurable — administrators can tune its behavior for their environment
- Monitoring covers both platform-level (infrastructure) and user-workload (application) concerns

## Commands and Syntax
No specific commands or configuration syntax are present on this landing page. Detailed commands appear in the sub-pages covering configuration, alerting, and metrics querying.

## Relationships
- **Cluster administration**: Monitoring is a core operational concern for cluster admins
- **Alerting**: Tightly coupled — alerts are driven by the monitoring stack's metrics
- **Prometheus/Thanos**: The underlying technology stack (covered in sub-pages)
- **User workload monitoring**: Extends the platform monitoring stack to observe application metrics
- **Logging and tracing**: Complementary observability pillars alongside monitoring

## Exam-Relevant Points
- The monitoring stack is **built-in** to OpenShift Container Platform — it ships pre-configured
- Monitoring serves two audiences: **cluster administrators** (platform metrics) and **developers** (user workload metrics)
- Key use cases: tracking health, tracking performance, and generating alerts
- Understanding the distinction between **cluster monitoring** (enabled by default) and **user workload monitoring** (must be explicitly enabled) is a common exam topic
- The monitoring stack is based on **Prometheus** (metrics collection), **Alertmanager** (alert routing), and **Thanos Querier** (federated querying)

