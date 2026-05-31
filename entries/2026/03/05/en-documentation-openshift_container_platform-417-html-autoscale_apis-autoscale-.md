---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/autoscale_apis/autoscale-apis
source: sources/en-documentation-openshift_container_platform-417-html-autoscale_apis-autoscale-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:27

## Overview
This page provides a reference index of the Autoscale APIs available in OpenShift Container Platform 4.17. It lists the four API resources used for autoscaling workloads and infrastructure, spanning both OpenShift-specific and upstream Kubernetes autoscaling API groups.

## Key Concepts
- **ClusterAutoscaler** (`autoscaling.openshift.io/v1`) — OpenShift-specific resource that configures cluster-level autoscaling (automatically adjusts the number of nodes in the cluster).
- **MachineAutoscaler** (`autoscaling.openshift.io/v1beta1`) — OpenShift-specific resource that configures autoscaling for MachineSets (controls min/max replicas of machines within a MachineSet).
- **HorizontalPodAutoscaler (HPA)** (`autoscaling/v2`) — Kubernetes-native resource that automatically scales the replica count of any resource implementing the scale subresource, based on specified metrics.
- **Scale** (`autoscaling/v1`) — Kubernetes-native subresource representing a scaling request for a resource (the target that HPA writes to).
- All four resources are typed as `object`.
- OpenShift autoscaling APIs live under the `autoscaling.openshift.io` API group; Kubernetes-native ones under `autoscaling`.
- MachineAutoscaler is `v1beta1` (not yet GA in the OpenShift API group), while ClusterAutoscaler is `v1`.

## Commands and Syntax
No commands or configuration examples are provided on this index page — it serves as a navigational reference to the individual API object documentation.

## Relationships
- **ClusterAutoscaler → MachineAutoscaler**: ClusterAutoscaler must exist before MachineAutoscalers can function; it sets cluster-wide scaling policy while MachineAutoscalers set per-MachineSet boundaries.
- **MachineAutoscaler → MachineSet**: Each MachineAutoscaler targets a specific MachineSet to control node scaling.
- **HorizontalPodAutoscaler → Deployments/ReplicaSets**: HPA adjusts pod replicas on resources that implement the scale subresource.
- **Scale subresource**: The common interface that HPA uses to read and write replica counts on target resources.
- Node-level autoscaling (ClusterAutoscaler + MachineAutoscaler) and pod-level autoscaling (HPA) are complementary — HPA scales pods, which may trigger ClusterAutoscaler to add nodes if resources are insufficient.

## Exam-Relevant Points
- Know the distinction between **ClusterAutoscaler** (cluster-wide, one per cluster) and **MachineAutoscaler** (per-MachineSet, many per cluster).
- ClusterAutoscaler is a **prerequisite** for MachineAutoscaler to work.
- HPA uses the `autoscaling/v2` API (not v1) in OCP 4.17 — v2 supports custom and external metrics, not just CPU.
- OpenShift-specific autoscaling resources use the `autoscaling.openshift.io` API group, distinguishing them from upstream Kubernetes `autoscaling` resources.
- MachineAutoscaler's `v1beta1` status signals it may evolve; ClusterAutoscaler at `v1` is stable.

