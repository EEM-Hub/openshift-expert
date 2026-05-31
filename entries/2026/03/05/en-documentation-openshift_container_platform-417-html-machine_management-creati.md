---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/creating-infrastructure-machinesets
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-creati.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:08

## Overview

This page covers how to create infrastructure machine sets in OpenShift Container Platform 4.17 to host infrastructure components (router, registry, monitoring, logging) on dedicated nodes that do not count against subscription entitlements. It provides sample MachineSet YAML for multiple cloud providers (AWS, Azure, Azure Stack Hub, GCP, IBM Cloud, IBM Power VS, Nutanix, RHOSP, vSphere) and explains how to label nodes, use machine config pools, and move workloads to infrastructure nodes.

## Key Concepts

- **Infrastructure nodes** run only cluster-supporting components and are **not counted toward subscription entitlements** — this is a key cost optimization.
- The Machine API must be operational; clusters with platform type `none` cannot use it, even if underlying hardware supports it.
- Infrastructure nodes are identified by the label `node-role.kubernetes.io/infra: ""`.
- A **taint** (`node-role.kubernetes.io/infra:NoSchedule`) should be applied to prevent user workloads from scheduling on infra nodes.
- Three methods to create infra nodes: **MachineSet**, **node labeling**, or **machine config pool (MCP)**.
- After adding NoSchedule taint, existing DNS pods become `misscheduled` — must delete or add tolerations.
- Components eligible to run on infra nodes (no subscription cost):
  - Default router / HAProxy-based Ingress Controller
  - Integrated container image registry
  - Cluster metrics/monitoring (including user-defined project monitoring)
  - Cluster aggregated logging
  - Red Hat Quay, ODF, ACM, ACS, GitOps, Pipelines, Service Mesh
- Any node running **any other workload** is a worker node requiring subscription coverage.

## Commands and Syntax

**Check cluster platform type:**
```bash
oc get infrastructure cluster -o jsonpath='{.status.platform}'
```

**Get infrastructure ID:**
```bash
oc get -o jsonpath='{.status.infrastructureName}{"\n"}' infrastructure cluster
```

**Get AMI ID from existing MachineSet (AWS):**
```bash
oc -n openshift-machine-api \
  -o jsonpath='{.spec.template.spec.providerSpec.value.ami.id}{"\n"}' \
  get machineset/<infrastructure_id>-<role>-<zone>
```

**Create MachineSet:**
```bash
oc create -f <machineset-file>.yaml
```

**Key MachineSet structure (all clouds):**
- `metadata.namespace`: always `openshift-machine-api`
- `spec.template.spec.metadata.labels`: must include `node-role.kubernetes.io/infra: ""`
- `spec.template.spec.taints`: should include `node-role.kubernetes.io/infra` with `NoSchedule`
- `machine.openshift.io/cluster-api-machine-role: infra` and `machine-type: infra` labels

**Label an existing node as infra:**
```bash
oc label node <node-name> node-role.kubernetes.io/infra=""
```

**Cloud-specific provider kinds:**
| Cloud | Kind | Key Instance Type |
|-------|------|-------------------|
| AWS | `AWSMachineProviderConfig` | `m6i.large` |
| Azure | `AzureMachineProviderSpec` | `Standard_D4s_v3` |
| Azure Stack Hub | `AzureMachineProviderSpec` | `Standard_DS4_v2` |
| GCP | `GCPMachineProviderSpec` | `n1-standard-4` |
| vSphere | `VSphereMachineProviderSpec` | N/A (specify CPU/memory) |

## Relationships

- **Machine API / Machine management** — infra MachineSets are a subset of general MachineSet management.
- **Subscriptions & licensing** — directly impacts which nodes count toward subscription costs.
- **Ingress Controller** — must be configured with `nodePlacement` to move routers to infra nodes.
- **Monitoring / Logging / Registry** — each of these operators must be configured separately to target infra nodes via node selectors and tolerations.
- **Machine Config Pools** — an alternative to MachineSets for managing infra node configuration.
- **Spot Instances / Spot VMs** — AWS and Azure MachineSets support non-guaranteed instances for cost savings (`spotMarketOptions` / `spotVMOptions`).

## Exam-Relevant Points

- **Infrastructure nodes do NOT count against subscriptions** — know what qualifies as an infra workload.
- The label is `node-role.kubernetes.io/infra: ""` — must be exact.
- The recommended taint is `node-role.kubernetes.io/infra:NoSchedule`.
- MachineSets live in the `openshift-machine-api` namespace.
- Platform type `none` **cannot** use Machine API — this cannot be changed post-install.
- Know the command to retrieve infrastructure ID: `oc get -o jsonpath='{.status.infrastructureName}{"\n"}' infrastructure cluster`.
- After tainting infra nodes, DNS pods may become misscheduled and need toleration or deletion.
- Moving workloads (router, registry, monitoring, logging) requires configuring each operator's `nodeSelector` and `tolerations` individually — creating the infra node alone is not sufficient.
- Azure: if your region supports availability zones, you **must** specify the zone to avoid persistent volume node affinity failures.

