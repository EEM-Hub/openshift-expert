---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:17

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Monitoring APIs reference guide. It serves as an index to the API objects used by OpenShift's monitoring stack, but the page itself contains no substantive technical content beyond identifying the guide's scope.

## Key Concepts
- OpenShift Container Platform exposes dedicated **Monitoring API objects** as part of its platform monitoring stack
- These are distinct API resources (Custom Resource Definitions) that configure and control monitoring behavior
- The monitoring APIs are versioned alongside the OCP release (this covers **4.17**)
- Monitoring APIs are separate from core Kubernetes APIs and from operator APIs

## Commands and Syntax
No commands or syntax are provided on this landing page. The detailed API object specifications are in sub-pages.

## Relationships
- **Monitoring stack**: These APIs define the custom resources that configure Prometheus, Alertmanager, and related monitoring components managed by the Cluster Monitoring Operator
- **Cluster Monitoring Operator**: Manages the lifecycle of monitoring components; these APIs are the declarative interface to that operator
- **Observability**: Monitoring APIs are one pillar alongside logging and tracing APIs
- **RBAC**: Access to monitoring APIs is governed by cluster roles (e.g., `cluster-monitoring-view`, `monitoring-edit`, `monitoring-rules-edit`)

## Exam-Relevant Points
- OpenShift has **dedicated monitoring API objects** beyond standard Kubernetes resources — know that these exist as a separate API group
- The monitoring APIs are a **reference-level** resource; exam questions may test knowledge of specific CRDs like `PrometheusRule`, `ServiceMonitor`, `PodMonitor`, and `AlertmanagerConfig`
- Monitoring API availability tracks the OCP version — API objects may differ between releases

