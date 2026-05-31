---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/logging/logging-5-8
source: sources/en-documentation-openshift_container_platform-417-html-logging-logging-5-8.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:59

## Overview
This page covers the release notes for Red Hat OpenShift Logging 5.8 (versions 5.8.0 through 5.8.4) on OpenShift Container Platform 4.17. Logging 5.8 has reached End of Life (November 3, 2025) and is replaced by Logging 6.0. The release notes detail deprecations, new features, bug fixes, known issues, and CVE patches across all 5.8.x releases.

## Key Concepts
- **Logging 5.8 is EOL** — reached End of Life on November 3, 2025; users should migrate to Red Hat Logging 6.0
- **Logging is a separate component** with its own release cycle, independent from core OpenShift Container Platform
- **Subscription channels**: `stable` provides updates only for the most recent logging release; use `stable-x.y` (e.g., `stable-5.7`) for prior releases
- **Deprecation in 5.8**: Elasticsearch, Fluentd, and Kibana are deprecated and planned for removal in Logging 6.0
- **Preferred stack**: Vector (collector) + LokiStack (storage) are the recommended and actively enhanced components
- **Multi-tenant ClusterLogForwarder**: In 5.8, multiple isolated, RBAC-protected `ClusterLogForwarder` CRs can be deployed in any namespace (not just `openshift-logging`)
- **LogFileMetricExporter**: No longer deployed by default with the collector; must be manually created as a CR to generate log metrics
- **Flow control / rate limiting**: Can limit log collection and forwarding volume by dropping excess records (input limits and output limits)
- **HTTP receiver (webhook)**: Collector can be configured as an HTTP server to receive logs
- **Audit policy configuration**: Can control which Kubernetes and OpenShift API server audit events are forwarded
- **LokiStack enhancements in 5.8.0**: Namespace-based log access control, PodDisruptionBudget support, default Affinity/Anti-Affinity policies, zone-aware replication, `1x.extra-small` size (up to 100GB/day), official Loki dashboard
- **Logging Console Plugin**: Can be enabled even when Elasticsearch is the default log store; supports log-based alert notifications in Developer perspective (OCP 4.14+)

## Commands and Syntax
- No specific CLI commands documented in release notes. Key CRs referenced:
  - `ClusterLogForwarder` — configures log forwarding pipelines, inputs, outputs, and filters
  - `LogFileMetricExporter` — CR to generate metrics from container logs
  - `LokiStack` — CR for deploying Loki-based log storage

- **Receiver input service naming convention**: `<CLF.Name>-<input.Name>` (fixed in 5.8.4)
- **Output validation**: Cloudwatch outputs require a secret; TLS authentication requires HTTPS URL; `tls.insecureSkipVerify` can be set without a secret (fixed in 5.8.3)

## Relationships
- **Cluster Logging Operator** manages `ClusterLogForwarder` and collector deployment (Vector or Fluentd)
- **Loki Operator** manages `LokiStack` deployments for log storage
- **OpenShift Elasticsearch Operator** manages Elasticsearch (deprecated)
- **Logging Console Plugin** integrates with OCP web console for log viewing and alerting
- Connects to **RBAC/ClusterRoles** for log read/write permissions tied to LokiStack
- Relates to **OCP Monitoring** via Prometheus metrics and alerting rules
- **Object storage** backends required by LokiStack (S3-compatible, with custom CA support)
- **Splunk** forwarding affected by OpenSSL 1.1.1 to 3.0.7 transition (TLS 1.2 RFC 5746 requirement)

## Exam-Relevant Points
- Logging is an **installable component** with its own release cycle, separate from OCP core
- **Elasticsearch, Fluentd, and Kibana are deprecated** in 5.8; **Vector + LokiStack** is the preferred stack
- **Multi-namespace ClusterLogForwarder** support requires the Logging Operator to watch all namespaces
- **LogFileMetricExporter** must be manually created — it is no longer auto-deployed with the collector
- LokiStack supports a **1x.extra-small** deployment size for up to 100GB/day ingestion
- **PodDisruptionBudget** is configured on LokiStack to maintain availability during cluster restarts
- Use `stable-x.y` channel to receive updates for a specific logging version (not just `stable`)
- Logging 5.8 EOL date: **November 3, 2025**; replacement is **Logging 6.0**
- ClusterLogForwarder supports **flow control/rate limiting** to prevent log overload
- Collector can act as an **HTTP receiver/webhook** for log ingestion
- **Audit policies** can filter which API server events are forwarded

