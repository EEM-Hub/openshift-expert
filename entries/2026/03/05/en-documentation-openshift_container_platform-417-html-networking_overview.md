---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_overview
source: sources/en-documentation-openshift_container_platform-417-html-networking_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:50

## Overview
The Networking overview page for OpenShift Container Platform 4.17 serves as an introduction and landing page for core networking concepts, basic architecture, and general networking tasks within OpenShift Container Platform. It is primarily a table-of-contents entry point rather than a content-rich page itself.

## Key Concepts
- OpenShift Container Platform has a dedicated **networking subsystem** covering fundamental concepts, architecture, and operational tasks
- Networking is a top-level documentation category, indicating its importance in the platform
- The networking documentation spans multiple OpenShift versions (3.x through 4.17+), showing it is a long-standing and evolving area
- The page is structured to cover three pillars: **concepts**, **architecture**, and **tasks**

## Commands and Syntax
- No specific commands or configuration syntax are provided on this overview page — it serves as a navigation hub to deeper networking topics

## Relationships
- **Parent topic** of all networking-related documentation including:
  - Cluster networking (SDN, OVN-Kubernetes)
  - Ingress/Routes
  - Services and service discovery
  - Network policies
  - DNS
  - Load balancing
  - Multus and multiple network interfaces
  - Egress controls
- Connects to **infrastructure** topics (how the cluster network is provisioned)
- Connects to **security** topics (network policies, TLS, egress firewalling)
- Connects to **application development** (exposing services via routes/ingress)

## Exam-Relevant Points
- Networking is a **major exam domain** — expect questions on SDN architecture, network policies, routes, services, and DNS
- Understanding the overall networking architecture (pod networking, service networking, external access) is foundational
- OpenShift 4.x networking differs significantly from 3.x — the default CNI plugin shifted from OpenShift SDN to OVN-Kubernetes in later 4.x releases
- Know that OpenShift networking covers both **cluster-internal** (pod-to-pod, service discovery) and **external access** (routes, ingress, load balancers) dimensions

