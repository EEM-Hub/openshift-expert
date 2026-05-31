---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/deleting-machine
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-deleti.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:08

## Overview
This page covers the process of deleting machines in OpenShift Container Platform 4.17, including the manual deletion procedure, the machine deletion lifecycle hooks (`preDrain` and `preTerminate`), and how etcd quorum protection integrates with the deletion process to safely replace control plane machines.

## Key Concepts
- Machines exist in the `openshift-machine-api` namespace
- **Do not delete a control plane machine unless the cluster uses a control plane machine set**
- The machine controller drains the node, deletes the cloud instance, then deletes the `Node` object
- If a machine belongs to a machine set, a new machine is immediately created to maintain replica count
- If draining fails (e.g., misconfigured PodDisruptionBudget), the machine controller cannot proceed — draining can be skipped via the `machine.openshift.io/exclude-node-draining` annotation
- **Lifecycle hooks** interrupt the deletion reconciliation at defined points:
  - `preDrain` — must be resolved before node draining begins (status condition: `Drainable`)
  - `preTerminate` — must be resolved before instance termination (status condition: `Terminable`)
- Each hook has a `name` and an `owner` (the hook-implementing controller)
- A single hook-implementing controller can manage multiple hooks
- Machine status conditions: `Drainable`, `Drained`, `Terminable`

## Commands and Syntax

**List machines:**
```bash
oc get machine -n openshift-machine-api
```

**Delete a machine:**
```bash
oc delete machine <machine> -n openshift-machine-api
```

**Lifecycle hook YAML (on Machine spec):**
```yaml
spec:
  lifecycleHooks:
    preDrain:
    - name: <hook_name>
      owner: <hook_owner>
    preTerminate:
    - name: <hook_name>
      owner: <hook_owner>
```

**Triggers for machine deletion:**
- `oc delete machine` by cluster-admin
- `machine.openshift.io/delete-machine` annotation
- MachineSet scaling down replicas
- Cluster autoscaler removing unnecessary nodes
- MachineHealthCheck replacing unhealthy machines

## Relationships
- **MachineSets** — if the deleted machine belongs to a set, a replacement is auto-created
- **Control Plane Machine Sets** — required before deleting control plane machines
- **etcd Operator** — uses `preDrain` hook (`EtcdQuorumOperator`, owner `clusteroperator/etcd`) to protect quorum during control plane replacement
- **Cluster Autoscaler** — can trigger machine deletion
- **MachineHealthCheck** — can trigger machine deletion for unhealthy machines
- **PodDisruptionBudgets** — can block node draining and stall deletion

## Exam-Relevant Points
- Machines live in the `openshift-machine-api` namespace — must specify `-n openshift-machine-api`
- Annotation `machine.openshift.io/exclude-node-draining` skips node drain
- Annotation `machine.openshift.io/delete-machine` marks a machine for deletion
- Deletion order: preDrain hooks → drain node → preTerminate hooks → remove cloud instance → delete Node object
- etcd quorum protection: the etcd Operator waits for a 4th control plane node to join and receive the full DB update before allowing the old member to be removed
- If draining fails, the machine stays in `Deleting` phase — it does not proceed to termination
- Control plane machines must NOT be deleted without a control plane machine set

