---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/monitoring_apis
source: sources/en-documentation-openshift_container_platform-421-html-monitoring_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:49

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Monitoring APIs reference guide. It serves as an index to the detailed specifications of monitoring-related API objects. The page itself contains no substantive technical content beyond identifying the document's scope.

## Key Concepts
- OpenShift Container Platform exposes **monitoring API objects** as part of its API surface
- These are dedicated APIs for the monitoring stack (distinct from core Kubernetes APIs)
- The monitoring APIs are versioned alongside the platform (documented here for OCP 4.21)
- Monitoring APIs define the custom resources and objects used to configure and interact with the built-in monitoring stack

## Commands and Syntax
No commands or syntax are provided on this landing page. The detailed API object specifications (fields, schemas, example manifests) are in the linked sub-pages.

## Relationships
- **Monitoring stack**: These APIs are the programmatic interface to OpenShift's built-in Prometheus-based monitoring (cluster monitoring operator, Alertmanager, Thanos)
- **Custom Resources**: Monitoring APIs typically include objects like `AlertingRule`, `AlertRelabelConfig`, `PrometheusRule`, `ServiceMonitor`, `PodMonitor`, and monitoring configuration CRDs
- **Observability**: Connects to logging, metrics, and alerting subsystems
- **Operator management**: The Cluster Monitoring Operator reconciles many of these API objects

## Exam-Relevant Points
- OpenShift has a **dedicated set of monitoring APIs** separate from core Kubernetes APIs
- Understanding which API objects control monitoring configuration (e.g., `PrometheusRule` for alerting rules, `ServiceMonitor` for scrape targets) is testable
- The monitoring APIs are platform-versioned — API availability may differ across OCP versions
- This is a reference document — exam candidates should know where to find API specifications in the official docs

