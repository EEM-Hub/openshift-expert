---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/network_apis
source: sources/en-documentation-openshift_container_platform-421-html-network_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:50

## Overview
This is the landing page for the Network APIs reference guide in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of all network-related API objects available in the platform. The page itself contains no substantive technical content beyond identifying the scope of the reference.

## Key Concepts
- **Network APIs** are a category of API objects in OpenShift Container Platform dedicated to networking functionality.
- These are distinct from other API categories (e.g., workload APIs, security APIs) and group all network-related custom resources and core resources.
- The reference covers OCP 4.21 specifically, though network APIs exist across versions (back to 3.x).
- Network API objects have detailed specifications (fields, types, descriptions) documented in sub-pages.

## Commands and Syntax
No commands or configuration syntax are provided on this index page. Sub-pages would contain the actual API object definitions (likely in YAML/JSON schema format).

## Relationships
- **API reference hierarchy**: Network APIs sit alongside other API categories (Workloads, Security, Storage, Config, etc.) in the OCP API reference documentation.
- **Networking subsystem**: These APIs underpin OCP networking features such as Routes, Ingress, NetworkPolicy, EgressFirewall, and SDN/OVN configuration.
- **Key API objects likely covered**: Route, Ingress, NetworkPolicy, EgressNetworkPolicy, Service, Endpoint, DNS configurations, and OVN-Kubernetes-specific CRDs.
- **Operators**: Network APIs are managed by operators like the Cluster Network Operator and Ingress Operator.

## Exam-Relevant Points
- Know that OpenShift has a dedicated set of **Network API objects** distinct from core Kubernetes networking resources.
- Understand that OCP extends Kubernetes networking with additional CRDs (e.g., `Route` is an OpenShift-specific API object, not a core Kubernetes resource).
- Be aware that network API specifications vary across OCP versions — always reference the correct version's documentation.
- The Network APIs category is a testable domain area for understanding how networking resources are declared and managed in OpenShift.

