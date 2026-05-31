---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/autoscale_apis
source: sources/en-documentation-openshift_container_platform-417-html-autoscale_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:29

## Overview
This is a reference landing page for the OpenShift Container Platform 4.17 Autoscale API objects. It serves as an index to detailed specifications for the autoscaling-related API resources. The page itself contains no substantive technical content beyond introducing the section.

## Key Concepts
- **Autoscale APIs** are a category of API objects in OpenShift Container Platform that govern automatic scaling behavior
- These APIs are part of the OpenShift REST API surface and follow Kubernetes-style API resource patterns
- The autoscale API group typically includes resources such as:
  - **HorizontalPodAutoscaler (HPA)** — scales pod replicas based on CPU/memory or custom metrics
  - **ClusterAutoscaler** — controls cluster-level autoscaling decisions (adding/removing nodes)
  - **MachineAutoscaler** — scales MachineSets to add or remove worker nodes
  - **VerticalPodAutoscaler (VPA)** — adjusts pod resource requests/limits automatically

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The detailed API specs (fields, status, spec definitions) are in the linked sub-pages.

## Relationships
- **Cluster infrastructure**: ClusterAutoscaler and MachineAutoscaler tie into the Machine API and MachineSets
- **Workload management**: HPA connects to Deployments, ReplicaSets, and the metrics pipeline (Prometheus/metrics-server)
- **Resource management**: VPA relates to resource requests/limits and scheduling
- **Monitoring**: Autoscaling decisions depend on metrics collected via the OpenShift monitoring stack

## Exam-Relevant Points
- Know the distinction between **HorizontalPodAutoscaler** (scales replicas) vs **ClusterAutoscaler** (scales nodes) vs **MachineAutoscaler** (scales MachineSets)
- ClusterAutoscaler is a **cluster-scoped singleton** resource; MachineAutoscaler references a specific MachineSet
- HPA is a **namespaced** resource that targets a scalable workload (Deployment, ReplicaSet, etc.)
- Autoscale APIs are part of the OpenShift API surface and can be managed via `oc` CLI or YAML manifests

