---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/index
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-ind.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:27

## Overview
Hosted control planes (HCP) is an OpenShift Container Platform feature that allows you to run control plane components as pods on a hosting (management) cluster, eliminating the need for dedicated physical or virtual machines for each control plane. This decouples the control plane from the data plane, enabling more efficient resource usage and faster cluster provisioning.

## Key Concepts
- **Hosted control planes**: Control planes deployed as pods on a management/hosting cluster rather than on dedicated nodes
- **Hosting cluster**: The OpenShift cluster that runs the hosted control plane pods
- **Hosted cluster**: A cluster whose control plane runs on the hosting cluster; its worker nodes run separately
- **Decoupled architecture**: Control plane and data plane (worker nodes) are separated — control plane lives on the hosting cluster, workers are standalone
- **Resource efficiency**: Multiple control planes can share the same hosting cluster infrastructure, reducing hardware/VM requirements
- **Available since OCP 4.17**: This is the documented version; feature maturity has evolved across releases

## Commands and Syntax
The source page is a top-level landing page and does not include specific commands. Subpages cover provisioning, management, and configuration procedures.

## Relationships
- **Cluster management**: HCP is an alternative deployment topology to standalone OpenShift clusters (IPI/UPI)
- **Multi-cluster management**: Ties into Red Hat Advanced Cluster Management (ACM/MCE) for lifecycle management of hosted clusters
- **Infrastructure providers**: Hosted control planes can target multiple platforms (AWS, bare metal, KubeVirt/OpenShift Virtualization, IBM Power, IBM Z)
- **Networking and storage**: Hosted clusters still require networking (load balancers, DNS) and storage configuration for worker nodes
- **Operators and upgrades**: Control plane operator versions and upgrade paths differ from standalone clusters

## Exam-Relevant Points
- Hosted control planes run control plane components **as pods**, not on dedicated machines
- The **hosting cluster** manages the control plane; worker nodes are provisioned separately
- HCP reduces infrastructure cost by consolidating multiple control planes onto shared infrastructure
- This is a distinct deployment model from traditional IPI/UPI installations — understand when and why to choose it
- Know the terminology distinction: **hosting cluster** (runs the control planes) vs. **hosted cluster** (the tenant cluster whose control plane is hosted)

