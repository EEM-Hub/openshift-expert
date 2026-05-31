---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/logging/index
source: sources/en-documentation-openshift_container_platform-417-html-logging-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:59

## Overview
This is the top-level landing page for the OpenShift Container Platform 4.17 Logging documentation. It introduces logging as the capability to collect, visualize, forward, and store log data for troubleshooting, performance analysis, and security threat detection.

## Key Concepts
- **Logging** in OpenShift serves four primary functions: **collect**, **visualize**, **forward**, and **store** log data
- Three use cases are highlighted: **troubleshooting issues**, **identifying performance bottlenecks**, and **detecting security threats**
- Logging is a top-level documentation category in OpenShift, indicating it is a major platform subsystem
- This is the OCP 4.17 version of the logging documentation (logging architecture has evolved significantly across versions)

## Commands and Syntax
No commands or configuration syntax are provided on this landing page — they reside in the sub-pages covering specific logging components.

## Relationships
- **Cluster Observability**: Logging is one of the three observability pillars alongside **monitoring** (metrics) and **distributed tracing**
- **ClusterLogging operator**: The underlying operator that deploys and manages the logging stack (covered in sub-pages)
- **Log forwarding (ClusterLogForwarder)**: Mechanism to send logs to external systems (Elasticsearch, Splunk, Kafka, CloudWatch, etc.)
- **LokiStack**: The preferred log storage backend in OCP 4.14+ (replacing the deprecated internal Elasticsearch stack)
- **Node logs / container logs / audit logs**: The three categories of logs collected by the platform

## Exam-Relevant Points
- Logging is **not installed by default** — it requires installing the Red Hat OpenShift Logging operator (and typically a log store operator like Loki)
- Know the four verbs: **collect, visualize, forward, store** — these map to distinct components in the logging architecture
- Logging serves troubleshooting, performance, and **security** purposes — security use cases (audit logs) are explicitly called out
- The logging stack is operator-managed, not a core platform component — this distinction matters for installation and lifecycle questions

