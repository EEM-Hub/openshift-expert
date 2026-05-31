---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring/about-ocp-monitoring
source: sources/en-documentation-openshift_container_platform-417-html-monitoring-about-ocp-moni.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:16

## Overview
OpenShift Container Platform ships with a preconfigured, preinstalled, and self-updating monitoring stack for core platform components. Cluster administrators can optionally enable monitoring for user-defined projects after installation, allowing developers and other users to define monitoring for their own services and pods.

## Key Concepts
- **Built-in monitoring stack**: OCP includes monitoring out of the box — it is preconfigured, preinstalled, and self-updating (no manual setup required for platform monitoring).
- **Core platform monitoring**: Enabled by default; covers core OCP components.
- **User-defined project monitoring**: Optional; must be explicitly enabled by a cluster administrator after installation.
- **Role separation**: Cluster admins enable the feature; developers/users then configure monitoring within their own projects.
- **Separate documentation set**: The monitoring stack has its own dedicated docs ("Monitoring stack for Red Hat OpenShift").

## Commands and Syntax
No commands or configuration syntax are provided on this introductory page.

## Relationships
- **Cluster administration**: Enabling user-defined monitoring is a cluster-admin task.
- **Prometheus/Alertmanager/Thanos**: The monitoring stack is built on these components (covered in deeper pages).
- **User workload monitoring**: Connects to topics on ServiceMonitor, PodMonitor, and PrometheusRule custom resources.
- **Observability**: Monitoring is one pillar alongside logging and tracing in OCP's observability story.

## Exam-Relevant Points
- The monitoring stack is **preconfigured and preinstalled** — no additional operator installation is needed for platform monitoring.
- Monitoring for **user-defined projects is not enabled by default** — a cluster administrator must enable it.
- The monitoring stack is **self-updating** as part of the platform.
- Know the distinction: **platform monitoring** (default on) vs. **user-defined project monitoring** (opt-in).

