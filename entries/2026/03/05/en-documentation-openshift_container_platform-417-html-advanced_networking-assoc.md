---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/advanced_networking/associating-secondary-interfaces-metrics-to-network-attachments
source: sources/en-documentation-openshift_container_platform-417-html-advanced_networking-assoc.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:16

## Overview

This page describes how OpenShift administrators can associate secondary network interface metrics with their corresponding `NetworkAttachmentDefinition` resources using the `pod_network_name_info` metric. This solves the problem of identifying which secondary interface (added via Multus CNI) belongs to which network when monitoring container network metrics.

## Key Concepts

- **Secondary interfaces** are additional network interfaces added to pods (e.g., via Multus CNI); their names depend on the order they are added, making identification difficult from metrics alone.
- **Network Metrics Daemon** is a daemonset that collects and publishes network-related metrics, supplementing kubelet's built-in `container_network_*` metrics.
- **`pod_network_name_info`** is a gauge metric with a fixed value of `0`, published by the Network Metrics Daemon. Its purpose is to carry labels that map interface names to network attachment definitions.
- The `network_name` label is derived from the `k8s.v1.cni.cncf.io/network-status` annotation added by Multus — formatted as `<nad-namespace>/<nad-name>`.
- Standard kubelet metrics (e.g., `container_network_receive_bytes_total`) include pod name, namespace, and interface name, but do **not** identify the network purpose of the interface.

## Commands and Syntax

**PromQL join pattern** — enrich any `container_network_*` metric with the network name:

```promql
(container_network_receive_bytes_total) + on(namespace,pod,interface) group_left(network_name) ( pod_network_name_info )
```

This pattern uses `group_left(network_name)` to pull the `network_name` label from `pod_network_name_info` onto the existing container network metric, joining on `namespace`, `pod`, and `interface`.

**Example metric output:**

```
pod_network_name_info{interface="net0",namespace="namespacename",network_name="nadnamespace/firstNAD",pod="podname"} 0
```

## Relationships

- **Multus CNI**: Adds secondary interfaces and the `k8s.v1.cni.cncf.io/network-status` annotation that this metric relies on.
- **NetworkAttachmentDefinition (NAD)**: The network name label is derived from the NAD resource name and namespace; different NADs distinguish different network classes/CNIs.
- **Prometheus / Monitoring stack**: The PromQL queries assume the OpenShift monitoring stack (Prometheus) is scraping these metrics.
- **Kubelet metrics**: `pod_network_name_info` is designed to be joined with existing kubelet `container_network_*` metrics — it has no value on its own.

## Exam-Relevant Points

- The `pod_network_name_info` metric always has a fixed value of **0** — it exists solely as a label carrier for PromQL joins.
- The `network_name` label format is `<namespace>/<NetworkAttachmentDefinition name>`.
- The PromQL join technique uses `+ on(namespace,pod,interface) group_left(network_name)` to enrich existing container network metrics.
- There are **8** standard kubelet `container_network_*` metrics (4 receive, 4 transmit: bytes, errors, packets, packets_dropped).
- Without `pod_network_name_info`, secondary interface metrics are ambiguous because interface names (e.g., `net0`) don't indicate which network they belong to.

