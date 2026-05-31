---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/monitoring
source: sources/en-documentation-openshift_container_platform-421-html-monitoring.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:49

## Overview
This is the top-level landing page for the **Monitoring** section of OpenShift Container Platform 4.21 documentation. It introduces the monitoring stack, which provides metrics and customized alerts to track the health and performance of applications running on OpenShift clusters.

## Key Concepts
- OpenShift includes a built-in **monitoring stack** that is pre-configured and deployed by default
- The monitoring stack provides two core capabilities: **metrics collection** and **customized alerting**
- Monitoring targets both **cluster infrastructure** and **user workloads**
- The stack is designed to track **health and performance** of applications

## Commands and Syntax
*(This landing page does not include specific commands — those are in the sub-pages covering configuration, alerting, and metrics querying.)*

## Relationships
- **Cluster Observability**: Monitoring is one pillar of observability alongside logging and tracing
- **Prometheus/Alertmanager**: The monitoring stack is built on Prometheus (metrics) and Alertmanager (alerts)
- **Operators**: The Cluster Monitoring Operator manages the monitoring stack lifecycle
- **User Workload Monitoring**: Extends the platform monitoring stack to scrape metrics from user-defined projects
- **Administration**: Monitoring configuration ties into cluster administration and RBAC

## Exam-Relevant Points
- The monitoring stack is **enabled by default** on OpenShift clusters — no installation required
- Monitoring covers both **platform components** and **user workloads** (user workload monitoring must be explicitly enabled)
- Understanding the difference between **cluster monitoring** (infrastructure) and **user workload monitoring** (applications) is a common exam topic
- The monitoring stack is based on the **Prometheus** ecosystem (Prometheus, Alertmanager, Thanos, Grafana in older versions)
- Configuring monitoring is done via **ConfigMap** objects in the `openshift-monitoring` and `openshift-user-workload-monitoring` namespaces

