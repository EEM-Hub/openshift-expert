---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/cluster_observability_operator
source: sources/en-documentation-openshift_container_platform-421-html-cluster_observability_ope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:37

## Overview
The Cluster Observability Operator (COO) is an OpenShift Container Platform component used to deploy and configure observability components. This is the top-level documentation landing page for COO in OCP 4.21, serving as an entry point to more detailed configuration and usage guides.

## Key Concepts
- **Cluster Observability Operator (COO)**: An operator that manages the deployment and configuration of observability components within OpenShift Container Platform.
- COO is a distinct component from the built-in monitoring stack — it provides an operator-based approach to managing observability.
- Available starting in OCP 4.x and documented through 4.21.

## Commands and Syntax
- No specific commands or configuration syntax provided on this landing page. Detailed procedures are in sub-pages covering COO installation, configuration, and usage.

## Relationships
- **Cluster Monitoring Operator**: COO complements or may overlap with the built-in cluster monitoring stack (Prometheus, Alertmanager, Grafana).
- **Observability stack**: Connects to metrics, logging, tracing, and alerting subsystems in OpenShift.
- **Operator Lifecycle Manager (OLM)**: COO is likely installed and managed via OLM as an optional operator.
- **User Workload Monitoring**: COO may provide an alternative or enhanced path for monitoring user-defined projects.

## Exam-Relevant Points
- COO is a **separate operator** from the default cluster monitoring — know the distinction between built-in monitoring and COO-managed observability.
- COO is used to **deploy and configure** observability components, not just monitor them — it is an operator that manages other observability tools.
- Available in OCP 4.21 — awareness of version availability may be relevant for exam scenarios.
- Understanding when to use COO vs. the built-in monitoring stack is a likely exam topic.

