---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/hosted-control-planes-overview
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-hos.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:27

## Overview

Hosted control planes (HCP) is an alternative deployment model for OpenShift Container Platform where the control plane runs as pods on a management cluster rather than on dedicated virtual or physical machines. This decouples the control plane from the data plane, enabling centralized multi-cluster management, stronger security boundaries, cost savings, and faster provisioning. HCP is managed through the multicluster engine for Kubernetes Operator and the `hypershift.openshift.io` API.

## Key Concepts

- **Management cluster** (aka hosting cluster): The OCP cluster where the HyperShift Operator runs and hosted control planes are hosted as pods
- **Hosted cluster**: An OCP cluster whose control plane and API endpoint live on the management cluster; includes both control plane and data plane
- **Hosted control plane**: The control plane components (etcd, API server, controller manager, VPN) running as pods on the management cluster
- **NodePool**: A scalable set of worker nodes attached to a HostedCluster
- **Data plane**: Compute, storage, networking where workloads run — lives in tenant's environment
- **Managed cluster**: RHACM-specific term for a cluster managed by a hub cluster — not the same as management cluster
- **Control Plane Operator**: A single operator in HCP that replaces the many individual operators in standalone OCP
- **HCP is enabled by default** in multicluster engine Operator
- **RHACM is not required** to use hosted control planes; multicluster engine Operator is sufficient

## Supported Platforms

- Bare metal (Agent provider)
- Non-bare-metal Agent machines (Technology Preview)
- OpenShift Virtualization
- AWS
- IBM Z
- IBM Power

## Key Differences: Standalone OCP vs Hosted Control Planes

| Area | Standalone OCP | Hosted Control Planes |
|------|---------------|----------------------|
| **Installation** | `openshift-install` or Assisted Installer | `hypershift.openshift.io` API (`HostedCluster`, `NodePool`) on existing cluster |
| **Configuration** | `config.openshift.io` API group | `HostedCluster` resource |
| **etcd encryption** | `APIServer` resource (AES-GCM/AES-CBC) | `HostedCluster` `SecretEncryption` field (AES-CBC or KMS for AWS) |
| **Operators** | Separate operator per control plane component | Single Control Plane Operator |
| **etcd storage** | Mounted on control plane nodes | Persistent Volume Claims |
| **Updates** | CVO + `ClusterVersion` resource; control plane and compute updated together | `.spec.release.image` on `HostedCluster`/`NodePool`; control plane and nodes updated independently |
| **Machine management** | `MachineSets` in `openshift-machine-api` | `NodePool` resource on management cluster |
| **Machine Config Operator** | Present | Does not exist; config via ConfigMap in `spec.config` of NodePool |
| **Autoscaling** | `ClusterAutoscaler` + `MachineAutoscaler` | `spec.autoScaling` in NodePool |
| **Machine health check** | `MachineHealthCheck` resource | `.spec.management.autoRepair` in NodePool |
| **Networking** | API server communicates with nodes directly (same VPC) | API server communicates via **Konnectivity** (different VPCs) |
| **Node-to-API** | Internal load balancer | External load balancer or NodePort |
| **Upgrade types** | In-place only | Both replace and in-place |
| **Web console** | Full control plane visibility and management | No control plane status, no machine config, no cluster updates via console |
| **OAuth** | Runs inside cluster, exposed via route | Runs in control plane, exposed via route/NodePort/LB on management cluster |

## Commands and Syntax

```bash
# Check HCP CLI version
hcp version

# Create hosted clusters using the hcp CLI (downloaded from multicluster engine Operator)
hcp create cluster <provider> ...
```

**Supported versions ConfigMap** (in `hypershift` namespace):
```yaml
apiVersion: v1
data:
  supported-versions: '{"versions":["4.17"]}'
kind: ConfigMap
metadata:
  labels:
    hypershift.openshift.io/supported-versions: "true"
  name: supported-versions
  namespace: hypershift
```

## Versioning

- Management cluster must run an OCP version supported by multicluster engine Operator (latest GA and two prior versions)
- HyperShift Operator can install hosted clusters at the management cluster version **plus two previous minor versions** (e.g., mgmt on 4.17 → can deploy 4.17, 4.16, 4.15, 4.14)
- Different hosted cluster versions can coexist on the same management cluster
- Control Plane Operator is released per OCP payload for **amd64, arm64, and multi-arch**

## Personas

- **Cluster service provider**: `cluster-admin` on management cluster; owns HyperShift Operator availability and control plane SLOs
- **Cluster service consumer**: Requests hosted clusters, manages NodePools, drives updates; typically no cloud credential access
- **Cluster instance administrator**: Equivalent to `cluster-admin` on the hosted cluster; may have limited control over updates/config
- **Cluster instance user**: Equivalent to developer; no access to OperatorHub or machines

## Relationships

- **multicluster engine Operator** → bundles HyperShift Operator → manages hosted clusters
- **RHACM** → includes multicluster engine Operator (but is not required)
- **HostedCluster** resource → references **NodePool** resources for compute
- **NodePool** replaces MachineSets, MachineAutoscaler, MachineHealthCheck, and MachineConfigPool concepts from standalone OCP
- Connects to **etcd encryption**, **cluster updates**, **networking (Konnectivity)**, and **Kubernetes RBAC** topics

## Exam-Relevant Points

1. Hosted control planes run as **pods** on the management cluster — no dedicated control plane machines
2. **multicluster engine Operator is required**; RHACM is optional
3. HCP uses `HostedCluster` and `NodePool` API resources (not `openshift-install`)
4. **Control plane and node pool updates are independent** — unlike standalone OCP
5. The **Machine Config Operator does not exist** in HCP; machine config is applied via ConfigMap referenced in NodePool's `spec.config`
6. API server-to-node communication uses **Konnectivity** (not direct), since they are in different VPCs
7. etcd uses **PVCs** (not local node storage) and is managed by the Control Plane Operator
8. Management cluster on 4.17 supports hosted clusters down to **4.14** (n-3)
9. **Both replace and in-place upgrades** are supported for node pools (standalone only supports in-place)
10. `ClusterVersion` resource changes are **ignored** in hosted clusters — updates go through `HostedCluster` and `NodePool` `.spec.release.image`
11. Autoscaling is configured via `spec.autoScaling` on NodePool (not ClusterAutoscaler/MachineAutoscaler)
12. Machine health checks use `.spec.management.autoRepair` on NodePool
13. The web console **cannot** show control plane status, manage machines, or perform updates for hosted clusters

