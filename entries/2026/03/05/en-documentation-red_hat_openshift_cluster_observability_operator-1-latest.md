---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_cluster_observability_operator/1-latest/
source: sources/en-documentation-red_hat_openshift_cluster_observability_operator-1-latest.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:06



## Overview

The Red Hat OpenShift Cluster Observability Operator (COO) is a separately installable operator that provides observability capabilities for OpenShift clusters. This is the top-level documentation index page for version 1-latest, organizing content into three categories: About, Installing and configuring, and Reference.

## Key Concepts

- **Cluster Observability Operator (COO)** is a distinct operator from the built-in cluster monitoring stack — it is installed separately and provides additional/alternative observability features.
- COO has its own release lifecycle independent of OpenShift Container Platform versions (versioned as "1-latest").
- **UI plugins** are a key feature — COO can extend the OpenShift web console with observability-related UI plugins.
- COO exposes a **Monitoring API** for programmatic interaction.

## Commands and Syntax

No specific commands on this index page. Key installation/configuration topics are covered in sub-pages:
- Installation and configuration of the operator itself
- Installation and management of UI plugins

## Relationships

- **OpenShift Monitoring Stack**: COO complements (and in some cases may replace components of) the built-in OpenShift monitoring based on Prometheus/Alertmanager.
- **OLM (Operator Lifecycle Manager)**: COO is installed via OLM as an operator.
- **OpenShift Web Console**: COO extends the console through UI plugins for observability dashboards and views.
- **Observability ecosystem**: Relates to Prometheus, Thanos, alerting, logging, and distributed tracing capabilities in OpenShift.

## Exam-Relevant Points

- COO is a **separate operator** that must be explicitly installed — it is not part of the default OpenShift monitoring stack.
- Know that COO provides **UI plugins** that enhance the OpenShift console with observability features.
- COO has its own **API reference** (Monitoring API package) distinct from the core OpenShift monitoring APIs.
- Installation is done through the standard operator installation process (OperatorHub/OLM).

