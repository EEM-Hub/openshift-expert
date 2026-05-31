---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/logging
source: sources/en-documentation-openshift_container_platform-417-html-logging.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:00

## Overview
This is the top-level landing page for the OpenShift Container Platform 4.17 Logging documentation. It introduces logging as the capability to collect, visualize, forward, and store log data for troubleshooting, performance analysis, and security threat detection.

## Key Concepts
- **Logging** in OpenShift serves four primary functions: **collect**, **visualize**, **forward**, and **store** log data
- Three use cases are highlighted: **troubleshooting issues**, **identifying performance bottlenecks**, and **detecting security threats**
- Logging is a top-level feature area in OpenShift (sits alongside Networking, Storage, Security, etc.)
- This is the index page — the substantive content lives in child pages covering configuration, log forwarding, log storage backends, etc.

## Commands and Syntax
No commands or configuration syntax are present on this landing page.

## Relationships
- **Cluster Observability**: Logging is one pillar of observability alongside monitoring and tracing
- **Log Forwarding (ClusterLogForwarder)**: Child topic for sending logs to external systems (Splunk, Elasticsearch, CloudWatch, Loki, etc.)
- **Cluster Logging Operator**: The operator that manages the logging stack deployment
- **Loki / Elasticsearch**: Log storage backends covered in sub-pages
- **Vector / Fluentd**: Log collector implementations covered in sub-pages
- **Security / Audit Logs**: Logging captures API server audit logs, which ties into security and compliance

## Exam-Relevant Points
- Logging is **not installed by default** — it requires installing the Cluster Logging Operator (and typically a log store operator like Loki Operator)
- Know the four verbs: **collect, visualize, forward, store** — these map to the components of the logging stack
- Logging is a distinct subsystem from OpenShift monitoring (Prometheus/Alertmanager) — they serve different purposes
- The logging stack architecture has changed significantly across versions: OpenShift 4.17 favors **Vector** (collector) + **LokiStack** (store) over the legacy Fluentd + Elasticsearch stack

