---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:29

## Overview
This is the landing page for the Network APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of network-related API objects. The page itself contains no substantive technical content — it is a navigational entry point.

## Key Concepts
- OpenShift Container Platform exposes **network API objects** as Kubernetes custom resources that govern cluster networking behavior.
- Network APIs are documented as a dedicated API reference category, separate from other API groups (e.g., Security, Storage, OAuth).
- The reference covers OCP 4.17 but the Network APIs section exists across versions back to 3.x.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The detailed API object specs (fields, status, spec blocks) would be found in the sub-pages.

## Relationships
- **Kubernetes API machinery**: Network APIs extend the core Kubernetes API with OpenShift-specific network resources (e.g., `Route`, `EgressNetworkPolicy`, `NetNamespace`, `ClusterNetwork`, `HostSubnet`).
- **SDN / OVN-Kubernetes**: Network API objects configure and reflect the state of the cluster's software-defined networking layer.
- **Ingress / Routes**: The `Route` API is a key network API that connects to ingress controllers and service exposure.
- **Operators**: The Cluster Network Operator and Ingress Operator consume and reconcile many of these API objects.

## Exam-Relevant Points
- Know that OpenShift has its own **network API objects** beyond standard Kubernetes networking primitives.
- Understand the distinction between Kubernetes-native networking resources (`Service`, `Ingress`, `NetworkPolicy`) and OpenShift-specific ones (`Route`, `EgressNetworkPolicy`).
- The Network APIs reference is version-specific — API objects and fields can change between OCP versions.

