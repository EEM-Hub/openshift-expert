---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/distributed_tracing
source: sources/en-documentation-openshift_container_platform-417-html-distributed_tracing.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:00

## Overview
Distributed tracing in OpenShift Container Platform 4.17 provides capabilities to store, analyze, and visualize microservices transactions as they pass through distributed systems. It is a top-level feature area in OpenShift, reflecting the platform's support for observability in microservices architectures.

## Key Concepts
- **Distributed tracing** tracks requests as they flow across multiple microservices, providing end-to-end visibility into transaction paths
- OpenShift provides distributed tracing as a platform-level capability, integrated into the cluster operator ecosystem
- Tracing helps identify latency bottlenecks, failure points, and dependencies between services
- This is the landing page for the distributed tracing documentation section — detailed sub-topics cover installation, configuration, and usage

## Commands and Syntax
No specific commands or configuration syntax are provided on this index page. Sub-pages would cover:
- Operator installation and configuration
- Instrumentation of workloads
- Querying and visualizing traces

## Relationships
- **Observability stack**: Distributed tracing sits alongside monitoring (Prometheus/Alertmanager) and logging (Loki/Vector) as one of the three pillars of observability in OpenShift
- **Operators**: Distributed tracing is deployed via operators (Red Hat OpenShift distributed tracing platform operator, based on Jaeger; and the Tempo operator for newer deployments)
- **OpenTelemetry**: The Red Hat build of OpenTelemetry Collector is used for collecting and forwarding trace data
- **Service Mesh**: Distributed tracing integrates closely with OpenShift Service Mesh, which can automatically inject tracing headers (Envoy sidecars)
- **Microservices architecture**: Tracing is most valuable in distributed/microservices deployments where a single user request traverses multiple services

## Exam-Relevant Points
- Distributed tracing in OpenShift is used to **store, analyze, and visualize** microservices transactions across distributed systems
- It is a distinct feature area from monitoring and logging within OpenShift's observability capabilities
- Distributed tracing is available in OpenShift 4.17 (and has been available across many prior versions back to 3.x)
- Deployment is operator-based — know that tracing requires installing the appropriate operator(s)
- The two main tracing backends in OpenShift are **Jaeger** (legacy/stable) and **Tempo** (newer, preferred direction)

