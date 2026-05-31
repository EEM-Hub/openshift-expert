---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/autoscale_apis
source: sources/en-documentation-openshift_container_platform-421-html-autoscale_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:36

## Overview
This is the landing page for the Autoscale APIs reference in OpenShift Container Platform 4.21. It serves as an index to the detailed API object specifications for autoscaling resources. The page itself contains no substantive technical content beyond introducing the section.

## Key Concepts
- OpenShift Container Platform exposes **autoscale API objects** as part of its API surface
- These APIs govern automatic scaling behavior for workloads running on the cluster
- The autoscale APIs are documented as a dedicated API reference category, separate from other API groups (e.g., workload APIs, network APIs)

## Commands and Syntax
No commands or syntax are provided on this landing page. The actual API object specs (fields, status, spec blocks) would be in the child pages.

## Relationships
- **HorizontalPodAutoscaler (HPA)**: The primary autoscale API object — scales pod replicas based on CPU/memory or custom metrics
- **ClusterAutoscaler**: Cluster-scoped resource that controls node-level autoscaling (adding/removing nodes)
- **MachineAutoscaler**: Works with the Machine API to define min/max replicas for MachineSets
- **VerticalPodAutoscaler (VPA)**: Adjusts resource requests/limits on pods rather than replica count
- These APIs interact with the **Metrics Server**, **Prometheus**, and the **Machine API** operator

## Exam-Relevant Points
- Know that autoscaling in OpenShift operates at **two levels**: pod-level (HPA/VPA) and cluster/node-level (ClusterAutoscaler + MachineAutoscaler)
- The autoscale APIs are distinct API objects with their own specs — they are not just CLI features but full Kubernetes/OpenShift API resources
- ClusterAutoscaler is **cluster-scoped** (one per cluster); MachineAutoscaler is **namespaced** and tied to specific MachineSets
- HPA requires a metrics source (Metrics Server or Prometheus adapter) to function

