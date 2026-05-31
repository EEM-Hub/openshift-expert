---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:02

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Machine API reference documentation. It serves as an index to the detailed specifications of machine API objects used to manage compute resources (Machines, MachineSets, MachineAutoscalers, etc.) in an OpenShift cluster.

## Key Concepts
- **Machine API** is a set of Kubernetes custom resources that manage the lifecycle of compute nodes in OpenShift clusters
- Core Machine API objects include: `Machine`, `MachineSet`, `MachineHealthCheck`, `MachineAutoscaler`, and `ClusterAutoscaler`
- The Machine API provides infrastructure-level abstraction, allowing OpenShift to create, scale, and delete nodes declaratively
- Machine API is available on **installer-provisioned infrastructure (IPI)** by default; limited support on UPI
- The API objects live in the `openshift-machine-api` namespace

## Commands and Syntax
```bash
# List machine API resources
oc get machines -n openshift-machine-api
oc get machinesets -n openshift-machine-api
oc get machinehealthchecks -n openshift-machine-api
oc get machineautoscalers -n openshift-machine-api
oc get clusterautoscaler

# Describe a specific machine API object
oc describe machine <machine-name> -n openshift-machine-api
```

## Relationships
- **MachineSets** create and manage **Machines**, which map to **Nodes**
- **MachineAutoscaler** adjusts **MachineSet** replicas based on demand
- **ClusterAutoscaler** sets cluster-wide scaling constraints consumed by MachineAutoscalers
- **MachineHealthCheck** monitors Node conditions and remediates unhealthy Machines
- Machine API integrates with cloud provider APIs (AWS, Azure, GCP, vSphere, etc.) for provisioning
- Related topics: cluster scaling, infrastructure management, node management

## Exam-Relevant Points
- Machine API objects reside in the `openshift-machine-api` namespace
- `MachineSet` is the primary mechanism for scaling worker nodes (analogous to `ReplicaSet` for pods)
- Control plane machines are managed separately and are **not** scaled via MachineSets (in most platforms)
- `MachineHealthCheck` automates node remediation — know the relationship between health check conditions and machine deletion/recreation
- The Machine API is a distinguishing feature of OpenShift vs. upstream Kubernetes
- Understanding the hierarchy: `ClusterAutoscaler` → `MachineAutoscaler` → `MachineSet` → `Machine` → `Node`

