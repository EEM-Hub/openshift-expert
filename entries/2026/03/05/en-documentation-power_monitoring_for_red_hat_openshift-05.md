---
source_url: https://docs.redhat.com/en/documentation/power_monitoring_for_red_hat_openshift/0.5
source: sources/en-documentation-power_monitoring_for_red_hat_openshift-05.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:04



## Overview
Power monitoring for Red Hat OpenShift (version 0.5) is a **Technology Preview** feature that enables monitoring and visualization of power consumption metrics across OpenShift clusters. It is built on **Kepler** (Kubernetes-based Efficient Power Level Exporter) and provides operators, custom resources, and dashboards for tracking energy usage at the container and node level.

## Key Concepts
- **Technology Preview only** — not fully supported; limited support scope per Red Hat's Technology Preview policy
- **Power monitoring Operator** — the operator that manages power monitoring components
- **Kepler** — the underlying technology that collects power consumption metrics from Kubernetes workloads
- **PowerMonitor custom resource** — the CR deployed to configure and enable power monitoring on a cluster
- **Version 0.5** is the latest documented version (with 0.4 and 0.3 also available)

## Commands and Syntax
No specific CLI commands are provided on this landing page. The documentation set covers:
- **Installing**: Deploy the Power monitoring Operator and create the PowerMonitor CR
- **Uninstalling**: Remove the operator, Kepler, and PowerMonitor CR
- **Configuring**: Customize Kepler settings for cluster-specific requirements
- **Visualizing**: Access dashboards for power monitoring metrics

## Relationships
- **Observability stack** — Power monitoring integrates with Red Hat OpenShift Observability tooling for infrastructure and application performance analysis
- **Operator Lifecycle Manager (OLM)** — the Power monitoring Operator is installed/managed via OLM
- **Prometheus/metrics** — Kepler exposes metrics that feed into OpenShift's monitoring stack and dashboards
- **Custom Resources** — follows the standard OpenShift pattern of operator + CR for lifecycle management

## Exam-Relevant Points
- Power monitoring is a **Technology Preview** feature — not GA, not fully supported
- The core component is **Kepler** (Kubernetes-based Efficient Power Level Exporter)
- Installation involves two steps: install the **operator**, then deploy the **PowerMonitor CR**
- Uninstallation requires removing both the operator and the PowerMonitor/Kepler custom resources
- Power metrics are visualized through **dashboards** (integrated with OpenShift console/observability)
- Falls under the broader **OpenShift Observability** umbrella

