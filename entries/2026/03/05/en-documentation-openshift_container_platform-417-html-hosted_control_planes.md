---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:30

## Overview
Hosted control planes (HCP) is an OpenShift Container Platform feature that allows you to run control plane components as pods on a management/hosting cluster, eliminating the need for dedicated physical or virtual machines for each cluster's control plane. This decouples the control plane from the data plane (worker nodes).

## Key Concepts
- **Hosted control planes**: Control planes deployed as pods on a hosting cluster rather than on dedicated machines
- **Hosting cluster**: The OpenShift cluster that runs the hosted control plane pods
- **Hosted cluster**: The cluster whose control plane runs on the hosting cluster; its worker nodes run separately
- Removes the infrastructure overhead of dedicated control plane nodes per cluster
- Available in OpenShift Container Platform 4.17

## Commands and Syntax
*(The page provided is a top-level landing page and does not include specific commands or configuration syntax.)*

## Relationships
- **Cluster management**: HCP is an alternative to the traditional standalone control plane deployment model
- **Multi-cluster management**: Closely related to Red Hat Advanced Cluster Management (ACM/MCE), which is typically used to provision and manage hosted clusters
- **Infrastructure providers**: HCP can run on various platforms (AWS, bare metal, KubeVirt/OpenShift Virtualization, etc.)
- **Cost and resource efficiency**: Reduces the number of machines needed for multi-cluster environments

## Exam-Relevant Points
- Hosted control planes run control plane components **as pods** on a hosting cluster — no dedicated control plane VMs/machines are required
- The distinction between the **hosting cluster** (runs the control plane pods) and the **hosted cluster** (the tenant cluster whose workloads run on separate worker nodes)
- This feature is available starting in OCP 4.17 (GA status may vary by platform)
- HCP fundamentally changes the control plane topology: control plane and data plane are **decoupled**

