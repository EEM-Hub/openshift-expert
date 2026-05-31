---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/monitoring_apis
source: sources/en-documentation-openshift_container_platform-417-html-monitoring_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:21

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Monitoring APIs reference guide. It serves as an index to the API objects used by the OCP monitoring stack, providing detailed specifications for each monitoring-related API resource. The actual API object details are contained in sub-pages.

## Key Concepts
- **Monitoring APIs** are a distinct set of API objects in OpenShift Container Platform dedicated to the monitoring subsystem
- These APIs define the custom resources and configurations that control how monitoring behaves in an OCP cluster
- The reference covers OCP version **4.17** specifically, though monitoring APIs exist across many OCP versions (3.x through 4.x)
- Monitoring APIs are separate from core Kubernetes APIs and are part of OpenShift's extended API surface

## Commands and Syntax
No specific commands or syntax are provided on this index page. The detailed API object specifications (fields, types, examples) are in the linked sub-pages.

## Relationships
- **Monitoring stack**: These APIs underpin the OCP monitoring stack (Prometheus, Alertmanager, Thanos)
- **Cluster Monitoring Operator**: The operator that reconciles many of these API objects
- **Alerting**: AlertingRule, AlertRelabelConfig, and similar CRDs are part of this API set
- **Prometheus/Thanos**: PrometheusRule, ServiceMonitor, PodMonitor CRDs connect to the Prometheus Operator
- **User-defined monitoring**: Some APIs control whether and how user workload monitoring is enabled

## Exam-Relevant Points
- Know that OpenShift has **dedicated monitoring API objects** beyond what upstream Kubernetes provides
- The monitoring APIs are versioned and documented per OCP release — API fields can change between versions
- Understanding which API objects exist (e.g., `PrometheusRule`, `ServiceMonitor`, `PodMonitor`, `AlertmanagerConfig`) and their purpose is foundational for monitoring-related exam questions
- The monitoring APIs are what administrators interact with when configuring cluster monitoring beyond the default settings

