---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/hosted_control_planes
source: sources/en-documentation-openshift_container_platform-421-html-hosted_control_planes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:40

## Overview
Hosted control planes (HCP) is an OpenShift Container Platform feature that allows you to run control plane components as pods on a management cluster, eliminating the need for dedicated physical or virtual machines for each control plane. This decouples the control plane from the data plane, enabling more efficient resource usage and faster cluster provisioning.

## Key Concepts
- **Hosted control planes**: Control planes deployed as pods on a hosting/management cluster rather than on dedicated nodes
- **Management cluster**: The OpenShift cluster that hosts the control plane pods for one or more hosted clusters
- **Hosted cluster**: A cluster whose control plane runs on the management cluster while worker nodes run separately
- **Control plane / data plane separation**: The control plane (API server, etcd, controllers) runs on the management cluster; worker nodes (data plane) run independently
- **HyperShift**: The upstream project and operator that powers hosted control planes in OpenShift
- **HostedCluster CR**: The custom resource that defines a hosted cluster
- **NodePool CR**: The custom resource that defines worker nodes for a hosted cluster

## Commands and Syntax
The source page is a landing/overview page and does not include specific commands. Hosted control planes are managed via the `hcp` CLI and the HyperShift operator CRDs (`HostedCluster`, `NodePool`).

## Relationships
- **Infrastructure providers**: Hosted control planes can be deployed on AWS, bare metal, OpenStack, and other platforms
- **Multi-cluster management**: Integrates with Red Hat Advanced Cluster Management (ACM/MCE) for lifecycle management
- **etcd**: Each hosted cluster's etcd runs as a pod on the management cluster rather than on dedicated control plane nodes
- **Networking**: Requires careful network configuration to connect hosted control plane pods to remote worker nodes
- **Cost/resource efficiency**: Directly relates to cluster provisioning, scaling, and infrastructure cost optimization

## Exam-Relevant Points
- Hosted control planes run control plane components **as pods** on a management cluster — no dedicated VMs/machines needed per control plane
- This architecture **decouples the control plane from the data plane**
- Key benefit: faster cluster provisioning, reduced infrastructure costs, centralized control plane management
- The management cluster hosts multiple hosted cluster control planes, enabling higher density
- Available starting in OpenShift 4.14+ (GA for certain platforms)

