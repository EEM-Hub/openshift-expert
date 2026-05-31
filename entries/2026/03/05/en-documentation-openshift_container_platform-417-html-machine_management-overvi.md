---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/overview-of-machine-management
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-overvi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:11

## Overview
This page provides a high-level overview of machine management in OpenShift Container Platform 4.17. Machine management enables administrators to interact with underlying cloud infrastructure (AWS, Azure, GCP, RHOSP, vSphere, and others) to provision, scale, and maintain cluster nodes. It is implemented via Custom Resource Definitions (CRDs) and the Machine API, which handles all node host provisioning after cluster installation.

## Key Concepts
- **Machine management** allows flexible control of underlying infrastructure and supports auto-scaling based on workload policies
- Implemented as **CRDs** (Custom Resource Definitions) — the Kubernetes API server handles the full lifecycle of machine objects
- The **Machine API Operator** provisions five key resources: `MachineSet`, `Machine`, `ClusterAutoscaler`, `MachineAutoscaler`, `MachineHealthCheck`
- **Machine**: Fundamental unit describing the host for a node; has a `providerSpec` defining compute node types per cloud platform
- **MachineSet**: Groups of compute machines; analogous to ReplicaSets for pods. Scale by changing the `replicas` field
- **Control plane machines cannot be managed by compute machine sets** — use **control plane machine sets** instead
- **MachineAutoscaler**: Automatically scales compute machines within min/max boundaries for a specified MachineSet
- **ClusterAutoscaler**: Cluster-wide autoscaler that sets scaling limits for cores, nodes, memory, GPU; can set priority and scaling policy (e.g., scale up only)
- `MachineAutoscaler` requires a `ClusterAutoscaler` to exist first; both are provided by the `ClusterAutoscalerOperator`
- **MachineHealthCheck**: Detects unhealthy machines, deletes them, and provisions replacements on supported platforms
- Each **MachineSet is scoped to a single availability zone**; the installer distributes MachineSets across zones automatically
- In Azure regions without multiple availability zones, **availability sets** ensure high availability
- **RHEL compute machines** (worker nodes) can be added to both UPI and IPI clusters

## Commands and Syntax
No specific CLI commands are shown on this overview page. Key operational patterns referenced:
- Scale a MachineSet: modify the `replicas` field in the `MachineSet` resource YAML
- Autoscaling requires: deploy `ClusterAutoscaler` first, then `MachineAutoscaler` per MachineSet
- Machine health checks are configured and deployed separately

## Relationships
- **CRDs and Operators**: Machine management extends Kubernetes via CRDs; the Machine API Operator manages the resources
- **Cluster API**: The Machine API is based on the upstream Cluster API project with OpenShift-specific extensions
- **Autoscaling**: ClusterAutoscaler integrates with the Machine API by extending the MachineSet API
- **Infrastructure types**: Supports both installer-provisioned infrastructure (IPI) and user-provisioned infrastructure (UPI)
- **Control plane machine sets**: Separate resource for managing control plane nodes (similar capabilities to compute MachineSets but for masters)
- **Supported platforms for compute MachineSets**: AWS, Azure, Azure Stack Hub, GCP, IBM Cloud, IBM Power VS, Nutanix, RHOSP, vSphere, bare metal
- **Supported platforms for control plane machine sets**: AWS, GCP, Azure, Nutanix, RHOSP, vSphere

## Exam-Relevant Points
- The Machine API Operator provisions exactly five resources: `MachineSet`, `Machine`, `ClusterAutoscaler`, `MachineAutoscaler`, `MachineHealthCheck`
- **Control plane machines cannot be managed by compute machine sets** — this is a common exam trap
- `MachineAutoscaler` **requires** `ClusterAutoscaler` to exist first
- MachineSets are scoped to a **single availability zone**
- The `replicas` field on a `MachineSet` controls scaling
- Machine management is implemented as **CRDs**
- Machine API handles **all node provisioning after installation** (not during)
- Autoscaler can be configured to scale up but **not** scale down (one-directional policy)
- `ClusterAutoscaler` can set limits on cores, nodes, memory, and GPU
- `MachineHealthCheck` detects unhealthy machines, deletes them, and creates replacements
- RHEL worker nodes can be added to existing clusters
- In OCP 3.11, multi-zone was difficult; from 4.1 onward, MachineSets across zones are automatic

