---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_overview/networking-dashboards_accessing-hosts
source: sources/en-documentation-openshift_container_platform-417-html-networking_overview-netwo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:50



## Overview
OpenShift Container Platform provides built-in networking dashboards accessible through the web console (**Observe → Dashboards**) for monitoring and analyzing network performance, identifying traffic patterns, and troubleshooting connectivity issues across the cluster.

## Key Concepts
- **Networking dashboards** are accessed via **Observe → Dashboards** in the OCP web console
- Three main dashboard categories exist for networking:
  - **Networking/Linux Subsystem Stats** — general networking metrics
  - **Networking/Infrastructure** — OVN-Kubernetes specific metrics
  - **Networking/Ingress** — Ingress Operator metrics
- **Network Observability Operator** provides an additional **Netobserv** dashboard when installed
- General networking metrics cover: **Network Utilisation**, **Network Saturation**, **Network Errors**
- OVN-Kubernetes metrics cover: **Networking Configuration**, **TCP Latency Probes**, **Control Plane Resources**, **Worker Resources**
- Ingress metrics include: incoming/outgoing bandwidth, HTTP error rates, HTTP server response latency
- Ingress metrics can be viewed by: **Top 10 Per Route**, **Top 10 Per Namespace**, **Top 10 Per Shard**

## Commands and Syntax
No CLI commands — this is entirely web console driven:
- Navigate to **Observe → Dashboards**
- Select the desired dashboard from the **Dashboards** drop-down list

## Relationships
- **OVN-Kubernetes**: The default SDN plugin whose metrics are surfaced in the Infrastructure dashboard
- **Ingress Operator**: Manages HAProxy-based routers; its performance metrics appear in the Ingress dashboard
- **Network Observability Operator**: Optional operator that adds deeper network flow visibility via the Netobserv dashboard
- **Monitoring stack**: These dashboards rely on Prometheus/Grafana monitoring infrastructure built into OCP

## Exam-Relevant Points
- Know the exact navigation path: **Observe → Dashboards**
- Know the three dashboard names and what each covers:
  - `Networking/Linux Subsystem Stats` → utilisation, saturation, errors
  - `Networking/Infrastructure` → OVN-Kubernetes metrics including TCP latency probes
  - `Networking/Ingress` → ingress bandwidth, HTTP errors, response latency
- The Network Observability Operator is **optional** and provides the **Netobserv** dashboard
- Ingress metrics support filtering by route, namespace, and shard (top 10 each)

