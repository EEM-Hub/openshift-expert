---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/logging/logging-6-0
source: sources/en-documentation-openshift_container_platform-417-html-logging-logging-6-0.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:59

## Overview
Logging 6.0 in OpenShift Container Platform allows cluster administrators to deploy a logging stack that collects and aggregates node system audit logs, application container logs, and infrastructure logs. It supports forwarding logs to various outputs and visualizing log data in the web console.

## Key Concepts
- **Three log types collected**: node system audit logs, application container logs, and infrastructure logs
- **Log forwarding**: logs can be sent to chosen outputs, including on-cluster, Red Hat managed log storage
- **Log visualization**: log data can be viewed in the OpenShift Container Platform web console
- **Separate release cadence**: Logging 6.0 releases independently from OpenShift Container Platform itself
- **Separate documentation**: Full Logging 6 docs live at [Red Hat OpenShift Logging](https://docs.redhat.com/en/documentation/red_hat_openshift_logging/), not in the main OCP docs

## Commands and Syntax
No specific commands or configuration syntax provided on this page — it serves as an overview/landing page pointing to the separate logging documentation set.

## Relationships
- **Cluster administration**: Logging is a cluster-admin responsibility
- **ClusterLogForwarder / ClusterLogging CRs**: Related custom resources for configuring logging (covered in the separate docs)
- **Log storage backends**: Connects to Elasticsearch, Loki, or other supported log stores
- **OpenShift Web Console**: Integration for log visualization
- **Node and pod infrastructure**: Source of the three log categories

## Exam-Relevant Points
- Logging collects **three distinct log types**: audit, application, and infrastructure
- Logging 6.0 is deployed by the **cluster administrator**
- Logging releases on a **different cadence** from OpenShift Container Platform — this is a commonly tested distinction
- Logging supports **forwarding** logs to external or on-cluster outputs
- The full logging documentation is maintained as a **separate documentation set** from the core OCP docs

