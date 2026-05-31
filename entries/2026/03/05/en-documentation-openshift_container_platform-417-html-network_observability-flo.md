---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_observability/flowmetric-api
source: sources/en-documentation-openshift_container_platform-417-html-network_observability-flo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:34

## Overview
The FlowMetric API (`flows.netobserv.io/v1alpha1`) allows users to generate custom observability metrics from collected network flow logs in OpenShift's Network Observability Operator. It provides fine-grained control over metric type, labels, filters, and associated dashboard charts.

## Key Concepts
- **FlowMetric** is a custom resource that defines how raw flow logs are transformed into Prometheus metrics
- Metrics are automatically prefixed with `netobserv_` in Prometheus
- Three metric types supported: **Counter** (rates like Bytes/Packets), **Histogram** (sampled values like latencies), **Gauge** (point-in-time values)
- **Labels** define the dimensions/granularity of the metric and directly impact cardinality — high-cardinality labels (IPs, MACs) should be avoided
- Prefer `SrcK8S_OwnerName`/`DstK8S_OwnerName` over `SrcK8S_Name`/`DstK8S_Name` to reduce cardinality
- **Filters** restrict which flows contribute to the metric, using field/value matching
- **Flatten** handles array-type fields (e.g., `Interfaces`, `NetworkEvents`) by generating one metric increment per array element
- **Direction** filter supports `Ingress` (FlowDirection 0|2), `Egress` (FlowDirection 1|2), or any
- **Divider** allows scaling metric values (Metric value = Flow value / Divider)
- **Remap** allows renaming flow fields to different Prometheus label names
- **Charts** can be auto-generated for the OCP Console administrator Dashboards menu

## Commands and Syntax
- Check cardinality of all Network Observability metrics:
  ```promql
  count({name=~"netobserv.*"}) by (name)
  ```
- Chart queries use `$METRIC` as a placeholder for the defined metric name:
  ```promql
  sum(rate($METRIC[2m])) by (Label1, Label2)
  ```
- Chart legend template syntax: `{{ Label }}` for variable substitution
- Filter `matchType` options: `Equal`, `NotEqual`, with field injection via `$(SomeField)`

## Relationships
- **Prometheus**: FlowMetric generates metrics scraped by Prometheus; cardinality management is critical
- **Network Observability Operator**: FlowMetric is part of the `netobserv` ecosystem, consuming flow logs collected by the operator's eBPF agent
- **OCP Console Dashboards**: Charts defined in FlowMetric appear in the administrator view under Dashboards
- **Flow log fields**: Labels, filters, valueField, and flatten all reference the JSON flow format (documented separately)

## Exam-Relevant Points
- FlowMetric API group: `flows.netobserv.io/v1alpha1`
- Metric names are auto-prefixed with `netobserv_`
- Three metric types: Counter, Histogram, Gauge — know when to use each
- Adding metrics/labels can significantly impact Prometheus memory usage
- Use OwnerName labels over pod Name labels to control cardinality
- `valueField` left empty counts flows rather than summing a specific field value
- Direction filter values map to FlowDirection codes: Ingress=0|2, Egress=1|2
- Charts require `dashboardName`, `queries`, `title`, and `type` fields
- Filters require `field` and `matchType`; `value` supports field injection with `$(FieldName)`

