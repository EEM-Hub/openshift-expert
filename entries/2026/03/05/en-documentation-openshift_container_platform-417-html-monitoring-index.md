---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring/index
source: sources/en-documentation-openshift_container_platform-417-html-monitoring-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:16

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Monitoring documentation section. It introduces the monitoring stack, which provides metrics and customized alerts to track the health and performance of applications running on OpenShift Container Platform clusters.

## Key Concepts
- **Monitoring stack**: A built-in, pre-configured set of components for collecting metrics and generating alerts in OpenShift clusters
- The monitoring stack serves two primary purposes: **metrics collection** and **customized alerting**
- Monitoring targets both **cluster health** and **application performance**
- The monitoring documentation covers both **configuring** and **using** the stack

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Detailed commands appear in the sub-pages covering:
- Configuring the monitoring stack
- Managing metrics
- Managing alerts
- Reviewing monitoring dashboards

## Relationships
- **Cluster Administration**: Monitoring is a core cluster operations concern, tightly linked to cluster health management
- **Alerting**: The monitoring stack feeds into the alerting subsystem (Alertmanager)
- **Prometheus/Thanos**: The underlying technology stack (covered in sub-pages)
- **User Workload Monitoring**: Extends platform monitoring to user-defined projects
- **Observability**: Monitoring is one pillar alongside logging and tracing

## Exam-Relevant Points
- OpenShift includes a **built-in monitoring stack** — it is not an optional add-on
- The monitoring stack provides both **metrics** and **alerts** out of the box
- Monitoring applies to **applications** running on the cluster, not just infrastructure
- This documentation applies to OCP **4.17** (version-specific configuration details may vary)

