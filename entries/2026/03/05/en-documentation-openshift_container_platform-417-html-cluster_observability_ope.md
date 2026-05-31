---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cluster_observability_operator/cluster-observability-operator-overview-1
source: sources/en-documentation-openshift_container_platform-417-html-cluster_observability_ope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:44



## Overview
The Red Hat OpenShift Cluster Observability Operator (COO) is an operator for OpenShift that provides observability capabilities for clusters. This page serves as the introductory/landing page for the COO documentation (version 1-latest), covering its features, release notes, and support information.

## Key Concepts
- **Cluster Observability Operator (COO)** is a dedicated operator for managing observability features in OpenShift clusters
- It is a separate product from the built-in OpenShift monitoring stack
- Current documented version is **1-latest**
- The operator is maintained by Red Hat and has its own product documentation space

## Commands and Syntax
No commands or configuration syntax are provided on this landing page.

## Relationships
- **OpenShift Container Platform**: COO runs on top of OCP and complements or extends its built-in monitoring capabilities
- **OpenShift Monitoring Stack**: COO is distinct from the default in-cluster monitoring (Prometheus, Alertmanager) that ships with OCP
- **OLM (Operator Lifecycle Manager)**: COO is likely installed and managed via OLM as an operator
- **Observability domain**: Relates to metrics, logging, tracing, and alerting capabilities in the cluster

## Exam-Relevant Points
- The Cluster Observability Operator is a **separate product/operator** from the built-in OpenShift monitoring stack
- Know that COO exists as a distinct installable operator for enhanced observability
- It has its own documentation and versioning (1-latest) independent of OCP version

