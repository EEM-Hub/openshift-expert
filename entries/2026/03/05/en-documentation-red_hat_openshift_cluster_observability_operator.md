---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_cluster_observability_operator/
source: sources/en-documentation-red_hat_openshift_cluster_observability_operator.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:06



## Overview

The Red Hat OpenShift Cluster Observability Operator (COO) is a separately installable operator that provides observability capabilities for OpenShift clusters. This is the top-level documentation index page for version 1-latest, organizing content into three categories: About, Installing and Configuring, and Reference.

## Key Concepts

- **Cluster Observability Operator (COO)** is a distinct operator from the built-in cluster monitoring stack — it is installed separately and provides additional/alternative observability features
- COO is delivered as its own product documentation set, separate from core OpenShift docs, indicating it has its own release lifecycle
- The operator supports **UI plugins** that extend the OpenShift web console with observability views
- COO has its own **API reference**, meaning it introduces custom resources (CRDs) for managing observability configuration

## Commands and Syntax

No specific commands on this index page. Sub-pages cover:
- Installation and configuration procedures
- UI plugin installation and management
- API/CRD specifications

## Relationships

- **OpenShift Monitoring Stack**: COO complements (and in some cases may replace components of) the built-in monitoring based on Prometheus/Alertmanager
- **OLM (Operator Lifecycle Manager)**: COO is installed via OLM as an operator
- **OpenShift Web Console**: UI plugins extend the console with observability dashboards and views
- **Observability ecosystem**: Relates to metrics, logging, tracing, and alerting topics in OpenShift

## Exam-Relevant Points

- COO is a **separately installed operator** — it is not part of the default cluster monitoring stack
- Know the distinction between the built-in monitoring (Cluster Monitoring Operator) and the Cluster Observability Operator
- COO supports **UI plugins** as an extension mechanism for the web console
- COO has its own CRDs and API surface (relevant for knowing which custom resources to configure)

