---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_logging/6.4
source: sources/en-documentation-red_hat_openshift_logging-64.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:07

## Overview
Red Hat OpenShift Logging 6.4 is the logging subsystem for OpenShift Container Platform. This page serves as the top-level documentation hub for version 6.4, organizing content into sections covering installation, configuration, usage, and upgrading of the logging stack, which is built around the Loki Operator and the Red Hat OpenShift Logging Operator.

## Key Concepts
- **OpenShift Logging 6.x** is the current major version line (6.0 through 6.4), representing a significant architecture shift from the 5.x line.
- The logging stack comprises three key operators: **Loki Operator**, **Red Hat OpenShift Logging Operator**, and **Cluster Observability Operator (COO)**.
- **LokiStack** is the log storage backend — Loki has replaced Elasticsearch as the default log store in the 6.x line.
- **Log forwarding** is the mechanism for routing logs from cluster nodes to the log store or external destinations.
- **UIPlugin** is a component related to the logging UI (referenced in uninstall docs), likely integrating with the OpenShift web console via COO.
- Version compatibility between OpenShift Logging and OpenShift Container Platform must be explicitly verified.

## Commands and Syntax
No specific commands on this index page. Key operational docs are linked:
- **Installing**: Install Loki Operator, Logging Operator, and COO
- **Configuring**: Configure log forwarding and LokiStack
- **Scheduling**: Control placement/scheduling of log forwarding and LokiStack resources (node selectors, tolerations)
- **Alerts**: Configure logging-specific alerts
- **Upgrading**: Migration path from Logging 5.x to 6.x

## Relationships
- **Cluster Observability Operator (COO)** — Logging 6.x integrates with COO for UI and observability features.
- **Loki / LokiStack** — The log storage layer; replaced Elasticsearch starting in Logging 6.x.
- **Log forwarding (ClusterLogForwarder)** — Connects to configuring logging pipelines and outputs.
- **OpenShift Container Platform** — Logging is a layered product installed via OLM operators on top of OCP; version compatibility matters.
- **Upgrading from 5.x** — The 5-to-6 upgrade is a major migration (Elasticsearch → Loki, ClusterLogging CR changes).

## Exam-Relevant Points
- OpenShift Logging 6.x uses **Loki** (not Elasticsearch) as the default log store.
- Installation requires **three operators**: Loki Operator, Red Hat OpenShift Logging Operator, and Cluster Observability Operator.
- Uninstalling logging involves removing the operators **and** the UIPlugin resource.
- Log forwarding and LokiStack resources can be **scheduled** to specific nodes (relevant for infrastructure node placement questions).
- Always verify **version compatibility** between the logging operator version and the OCP version.
- The upgrade path from Logging 5 to 6 is a documented procedure — not an in-place automatic upgrade.

