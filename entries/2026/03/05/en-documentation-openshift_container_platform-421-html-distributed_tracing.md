---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/distributed_tracing
source: sources/en-documentation-openshift_container_platform-421-html-distributed_tracing.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:39

## Overview
Distributed Tracing in OpenShift Container Platform 4.21 provides capabilities to store, analyze, and visualize microservices transactions as they pass through distributed systems. This is a top-level documentation section that covers configuring and using distributed tracing within the platform.

## Key Concepts
- **Distributed tracing** tracks requests as they flow through multiple microservices in a distributed architecture
- Enables **storage, analysis, and visualization** of transaction data across services
- Helps operators and developers understand request flows, identify bottlenecks, and troubleshoot latency issues in microservice-based applications
- This is a platform-level capability provided by OpenShift (not just an application-level concern)

## Commands and Syntax
*(The source page is a landing/index page and does not include specific commands or configuration syntax.)*

## Relationships
- Falls under the broader **OpenShift Container Platform 4.21** documentation
- Related to **observability** capabilities alongside monitoring, logging, and metrics
- Historically backed by **Red Hat OpenShift distributed tracing platform** (based on Jaeger/Tempo) and the **OpenTelemetry Collector**
- Connects to **Service Mesh** — distributed tracing is often deployed alongside or as part of OpenShift Service Mesh
- Interacts with **Operators** — tracing components are typically installed and managed via Operators from OperatorHub

## Exam-Relevant Points
- Distributed tracing in OpenShift is used to **trace microservices transactions across distributed systems**
- It is a distinct observability pillar alongside monitoring and logging
- Know that distributed tracing is a **configurable platform feature** (not enabled by default) — it requires operator installation and configuration
- The three key capabilities are: **store, analyze, and visualize** transaction data

