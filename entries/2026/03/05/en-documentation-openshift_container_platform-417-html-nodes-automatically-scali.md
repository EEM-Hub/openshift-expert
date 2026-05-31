---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/automatically-scaling-pods-with-the-custom-metrics-autoscaler-operator
source: sources/en-documentation-openshift_container_platform-417-html-nodes-automatically-scali.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:54

## Overview
The Custom Metrics Autoscaler Operator enables automatic pod scaling in OpenShift Container Platform based on custom metrics beyond CPU and memory. It is built on the Kubernetes-based Event Driven Autoscaler (KEDA) and extends the built-in Horizontal Pod Autoscaler (HPA). It is an independently versioned, installable component with its own release cycle.

## Key Concepts
- **KEDA (Kubernetes-based Event Driven Autoscaler)**: The upstream project that the Custom Metrics Autoscaler Operator is built on
- **ScaledObject**: Custom resource that defines scaling rules for a deployment/workload
- **ScaledJob**: Custom resource for scaling Kubernetes Jobs based on event triggers
- **KedaController**: Custom resource that configures the KEDA controller; automatically created on install (as of 2.17.2)
- **Triggers**: Event sources that drive scaling decisions (Cron, Kafka, Prometheus, Kubernetes workload, CPU, Memory, etc.)
- **Fallback**: Mechanism to define default scaling behavior when a trigger's metrics source is unavailable; supports both `AverageValue` and `Value` metric types (as of 2.18.1)
- **TriggerAuthentication**: Custom resource for securely providing credentials to triggers
- The Operator has a **distinct release cycle** from core OpenShift — compatibility is governed by the Red Hat OpenShift Life Cycle Policy
- Supports architectures: `amd64`, `ppc64le`, `arm64`, and `s390x` (s390x added in 2.18.1)

## Commands and Syntax
- **Force activation annotation**:
  ```yaml
  metadata:
    annotations:
      autoscaling.keda.sh/force-activation: "true"
  ```
- **Exclude labels from HPA propagation**:
  ```yaml
  metadata:
    annotations:
      scaledobject.keda.sh/hpa-excluded-labels: "label1,label2"
  ```
- **Pause scaling down** (without preventing scale-up): annotation-based, details in KEDA issue 6902
- **Pause scaling up** (without preventing scale-down): annotation-based, details in KEDA issue 7022
- **Paused replicas annotation**: `autoscaling.keda.sh/paused-replicas`
- **HPA ownership transfer annotation**: `scaledobject.keda.sh/transfer-hpa-ownership`
- **metricType** field replaces deprecated `type` field for CPU/Memory triggers

## Relationships
- **HPA**: The Custom Metrics Autoscaler builds on top of the native OpenShift HPA; it creates and manages HPA resources
- **Kafka**: Deep integration via Kafka scaler/trigger, supports partition-based scaling, SASL auth, Kerberos (via volume mounts)
- **Prometheus**: Can use external Prometheus as a metrics source (with custom CA certificates)
- **Cron trigger**: Time-based scaling (added in 2.14.1-454); requires timezone data in container images
- **Kubernetes workload trigger**: Scale based on pod count matching a label selector (added in 2.17.2)
- **Service CA certificates**: Custom CA certs configurable via KedaController CR for connecting to external TLS-enabled services
- **Bound service account tokens**: Supported as of 2.17.2, replacing legacy tokens

## Exam-Relevant Points
- The Custom Metrics Autoscaler Operator is **built on KEDA** and extends the **HPA** — it does not replace HPA
- It is an **optional, separately installed Operator** with its own version lifecycle
- You must **remove any previously installed Technology Preview or community KEDA** before installing
- The **KedaController CR is automatically created** during installation (since 2.17.2); it can be edited post-install
- Key custom resources: **ScaledObject**, **ScaledJob**, **KedaController**, **TriggerAuthentication**
- The `type` field for CPU/Memory triggers is **removed** — use `metricType` instead
- Supported trigger types include: **Cron**, **Kafka**, **Prometheus**, **Kubernetes workload**, **CPU**, **Memory**
- Custom CA certificates can be loaded via **config maps** in the KedaController object for external service connectivity
- The operator pod root filesystem is **read-only** (security hardening since 2.14.1-467)
- Current version 2.18.1-2 supports OCP **4.12 through 4.21**

