---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/power_monitoring/visualizing-power-monitoring-metrics
source: sources/en-documentation-openshift_container_platform-417-html-power_monitoring-visualiz.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:27



## Overview

This page covers how to visualize power monitoring metrics in OpenShift Container Platform 4.17 using built-in dashboards. Power monitoring is a **Technology Preview** feature that relies on the Power Monitoring Operator and Kepler to collect and display power consumption data at cluster, node, namespace, and pod levels.

## Key Concepts

- **Power monitoring** is a **Technology Preview** feature — not supported under production SLAs, not recommended for production use
- Two dashboard types exist: **Power Monitor / Overview** and **Power Monitor / Namespace (Pods)**
- **Kepler** (Kubernetes Efficient Power Level Exporter) must be deployed to collect power metrics
- Power consumption is categorized as **total**, **active**, and **idle** CPU power
- Metrics can be grouped by **zones** (power zones)
- Dashboards are accessed via **Observe → Dashboards** in the web console
- Developers with `view` permissions on `openshift-power-monitoring` namespace can access dashboards, but only see the **Overview** dashboard (not the Namespace/Pods dashboard)

## Commands and Syntax

No CLI commands — this is entirely web console driven:

- **Admin path**: Observe → Dashboards → select dashboard from dropdown
- **Developer path**: Observe → Dashboard → select dashboard from dropdown
- **Required namespace for Kepler**: `openshift-power-monitoring`

## Relationships

- **Power Monitoring Operator**: Must be installed as a prerequisite (covered in separate installation docs)
- **Kepler**: The underlying data collector that must be deployed before dashboards show data
- **User-defined project monitoring**: Must be enabled (links to monitoring stack configuration)
- **RBAC**: Cluster-admin sees both dashboards; developers need explicit `view` permission on `openshift-power-monitoring` namespace and only see the Overview dashboard

## Exam-Relevant Points

- Power monitoring is **Technology Preview** — know its support status
- Two dashboards: **Overview** (cluster/node level) and **Namespace (Pods)** (namespace/pod level)
- Prerequisites: Power Monitoring Operator installed + Kepler deployed + user-defined project monitoring enabled
- Developers need `view` permissions on `openshift-power-monitoring` namespace
- Developers can only access the **Overview** dashboard, not the Namespace (Pods) dashboard
- The Namespace (Pods) dashboard shows **top 10** power-consuming namespaces
- Power metrics are broken down into **total, active, and idle** consumption

