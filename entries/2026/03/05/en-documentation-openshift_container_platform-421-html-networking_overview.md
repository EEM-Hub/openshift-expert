---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/networking_overview
source: sources/en-documentation-openshift_container_platform-421-html-networking_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:51

## Overview
The Networking Overview page serves as the entry point to OpenShift Container Platform's networking documentation (version 4.21). It introduces core networking concepts, basic architecture, and general networking tasks. As a landing page, it frames the scope of OCP networking rather than providing deep technical detail.

## Key Concepts
- OpenShift Container Platform has a dedicated networking subsystem covering fundamental concepts, architecture, and operational tasks
- Networking is a top-level documentation category, reflecting its importance in the platform
- The networking docs span multiple OCP versions (from 3.x through 4.21), indicating significant evolution over time
- OCP networking documentation is structured around: concepts, architecture, and tasks

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page.

## Relationships
- **Cluster infrastructure**: Networking underpins pod-to-pod, service-to-service, and external-to-cluster communication
- **Installation**: Network plugin selection (OVN-Kubernetes, OpenShift SDN) happens at install time
- **Security**: Network policies, ingress/egress controls, and TLS termination tie networking to cluster security
- **Routes and Ingress**: External access to applications depends on the networking layer
- **Services**: Kubernetes Service objects and DNS resolution are core networking primitives
- **Operators**: The Cluster Network Operator manages networking component lifecycle

## Exam-Relevant Points
- Networking is a foundational pillar of OpenShift — expect exam questions on SDN concepts, network policies, routes, services, and DNS
- Understanding the relationship between Kubernetes networking primitives and OpenShift-specific extensions (Routes, OpenShift SDN/OVN-Kubernetes) is critical
- This is a high-level overview page; the detailed sub-topics (network policy, ingress, egress, DNS, proxy) are where testable content lives

