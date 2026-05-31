---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/logging/logging-6-2
source: sources/en-documentation-openshift_container_platform-417-html-logging-logging-6-2.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:00

## Overview
Logging 6.2 in OpenShift Container Platform enables cluster administrators to deploy a logging stack that collects and aggregates three types of logs: node system audit logs, application container logs, and infrastructure logs. Logs can be forwarded to chosen outputs (including on-cluster Red Hat managed log storage) and visualized in the web console.

## Key Concepts
- **Logging 6.2** is the logging subsystem for OpenShift Container Platform 4.17
- Three log types collected: **node system audit logs**, **application container logs**, and **infrastructure logs**
- Logging is deployed by the **cluster administrator**
- Logs can be forwarded to multiple outputs, including on-cluster Red Hat managed log storage
- Log data can be visualized directly in the **OpenShift Container Platform web console**
- Logging releases on a **different cadence** from OpenShift Container Platform itself — it is versioned and documented separately

## Commands and Syntax
No specific commands or configuration syntax provided on this overview page.

## Relationships
- **Cluster administration**: Logging deployment is a cluster-admin responsibility
- **Log forwarding**: Logging connects to external and on-cluster log storage backends (output destinations)
- **Web console**: Log visualization is integrated into the OCP web console
- **Separate documentation**: Logging 6 has its own documentation set at Red Hat OpenShift Logging (docs.redhat.com), distinct from the core OCP docs

## Exam-Relevant Points
- Logging collects **three distinct log types**: audit, application, and infrastructure
- Logging is a **cluster administrator** function (not available to regular users by default)
- Logging versions are **independent** of OpenShift Container Platform versions (separate release cadence)
- Log forwarding supports **multiple output destinations**, not just on-cluster storage
- Logging 6.x documentation lives in a **separate documentation set** from core OCP docs

