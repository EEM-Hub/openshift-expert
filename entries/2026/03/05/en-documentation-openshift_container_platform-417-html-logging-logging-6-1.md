---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/logging/logging-6-1
source: sources/en-documentation-openshift_container_platform-417-html-logging-logging-6-1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:00

## Overview
Logging 6.1 in OpenShift Container Platform enables cluster administrators to deploy a logging stack that collects and aggregates three types of logs: node system audit logs, application container logs, and infrastructure logs. Logging can forward logs to various outputs and provides visualization in the web console.

## Key Concepts
- **Logging 6.1** is the logging subsystem for OpenShift Container Platform 4.17
- Three log types collected: **node system audit logs**, **application container logs**, and **infrastructure logs**
- Logging releases on a **separate cadence** from OpenShift Container Platform itself
- Logging 6 documentation is maintained as a **separate documentation set** (Red Hat OpenShift Logging)
- Logs can be forwarded to chosen **log outputs**, including on-cluster, Red Hat managed log storage
- Log data can be **visualized** in the OpenShift Container Platform web console
- Deployment and management is a **cluster administrator** responsibility

## Commands and Syntax
No specific commands or configuration syntax provided on this page — it is an overview/landing page directing to the full Logging 6 documentation.

## Relationships
- **Cluster administration** — logging is a cluster-admin function
- **Log forwarding** — connects to log output/storage configuration (ClusterLogForwarder)
- **Web console** — log visualization is integrated into the OCP console
- **Separate release cycle** — logging is decoupled from the OCP release, meaning version compatibility must be checked independently
- **Red Hat OpenShift Logging** — the full docs live at a separate URL (docs.redhat.com)

## Exam-Relevant Points
- Logging collects **three distinct log types**: audit, application, and infrastructure
- Logging is deployed by a **cluster administrator**
- Logging 6 has its own **independent release cadence** from OCP
- Logs can be **forwarded to external outputs** or stored on-cluster
- The **web console** provides log visualization capabilities

