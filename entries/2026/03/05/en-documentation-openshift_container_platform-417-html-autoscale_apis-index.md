---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/autoscale_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-autoscale_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:28

## Overview
This is the landing page for the Autoscale APIs reference in OpenShift Container Platform 4.17. It serves as an index to the API objects related to autoscaling workloads, covering their specifications and usage. The actual API details are in sub-pages not included here.

## Key Concepts
- **Autoscale APIs** are a category of OpenShift API objects dedicated to automatically scaling workloads
- These are part of the OpenShift Container Platform REST API surface (not upstream Kubernetes alone)
- The APIs are version-specific — this references OCP 4.17

## Commands and Syntax
No specific commands or syntax are provided on this landing page. The detailed API object specifications (fields, spec/status structures, example manifests) reside in the linked sub-pages.

## Relationships
- **HorizontalPodAutoscaler (HPA)** — scales pod replicas based on CPU/memory or custom metrics
- **ClusterAutoscaler** — controls cluster-level autoscaling decisions (node scaling)
- **MachineAutoscaler** — scales MachineSets to add/remove nodes
- **VerticalPodAutoscaler (VPA)** — adjusts resource requests/limits on pods
- These APIs connect to the broader Machines API, Metrics/Monitoring stack, and workload controllers (Deployments, StatefulSets)

## Exam-Relevant Points
- Know the distinction between **HorizontalPodAutoscaler** (scales replicas), **ClusterAutoscaler** (cluster-wide node scaling policy), and **MachineAutoscaler** (scales specific MachineSets)
- Autoscale API objects are OpenShift-specific extensions on top of Kubernetes autoscaling APIs
- ClusterAutoscaler is a cluster-scoped singleton; MachineAutoscaler references a specific MachineSet
- Understanding which API object to use for pod-level vs. node-level scaling is a common exam topic

