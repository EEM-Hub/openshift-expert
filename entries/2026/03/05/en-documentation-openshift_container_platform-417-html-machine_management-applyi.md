---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/applying-autoscaling
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-applyi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:07

## Overview
This page covers autoscaling in OpenShift Container Platform, which involves two complementary resources: the **ClusterAutoscaler** (cluster-wide) and the **MachineAutoscaler** (per-MachineSet). Together they automatically adjust cluster size by adding or removing worker nodes based on scheduling demand and resource utilization. The cluster autoscaler requires the Machine API Operator to be operational.

## Key Concepts
- **ClusterAutoscaler** is cluster-scoped (not namespaced), sets global resource limits (CPU, memory, GPU, max nodes), and decides *when* to scale
- **MachineAutoscaler** is namespaced (`openshift-machine-api`), targets a specific MachineSet, and defines min/max replica counts — decides *what* to scale
- You **must** deploy at least one MachineAutoscaler for the ClusterAutoscaler to function; without it, the cluster autoscaler will never scale
- The cluster autoscaler adds nodes when pods fail to schedule due to insufficient resources
- **Automatic scale-down**: every 10 seconds the autoscaler checks for unnecessary nodes; default utilization threshold is `0.5` (50%)
- Nodes will **not** be removed if they run: pods with restrictive PDBs, kube-system pods without PDBs, pods without controller backing, pods with local storage, or pods annotated `safe-to-evict: "false"`
- `maxNodesTotal` must account for **all** machines (control plane + compute), not just autoscaled ones
- Resource calculations (min/max CPU, memory, GPU) include **all** nodes in the cluster, including control plane nodes the autoscaler doesn't manage
- The autoscaler does **not** correct existing values to be within configured ranges — it only constrains future scaling actions
- **Pod priority cutoff** (`podPriorityThreshold`): pods below this priority won't trigger scale-up and won't block scale-down
- **HPA interaction**: HPA creates replicas based on load → if resources insufficient, cluster autoscaler adds nodes → if load drops, HPA reduces replicas → autoscaler removes empty nodes

## Commands and Syntax

**ClusterAutoscaler resource** (`autoscaling.openshift.io/v1`):
```yaml
apiVersion: "autoscaling.openshift.io/v1"
kind: "ClusterAutoscaler"
metadata:
  name: "default"
spec:
  podPriorityThreshold: -10
  resourceLimits:
    maxNodesTotal: 24
    cores:
      min: 8
      max: 128
    memory:
      min: 4
      max: 256
    gpus:
    - type: nvidia-t4
      min: 0
      max: 16
  scaleDown:
    enabled: true
    delayAfterAdd: 10m
    delayAfterDelete: 5m
    delayAfterFailure: 30s
    unneededTime: 5m
    utilizationThreshold: "0.4"
  expanders: ["Random"]
```

**MachineAutoscaler resource** (`autoscaling.openshift.io/v1beta1`):
```yaml
apiVersion: "autoscaling.openshift.io/v1beta1"
kind: "MachineAutoscaler"
metadata:
  name: "worker-us-east-1a"
  namespace: "openshift-machine-api"
spec:
  minReplicas: 1
  maxReplicas: 12
  scaleTargetRef:
    apiVersion: machine.openshift.io/v1beta1
    kind: MachineSet
    name: worker-us-east-1a
```

**Priority expander ConfigMap** (namespace: `openshift-machine-api`):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-autoscaler-priority-expander
  namespace: openshift-machine-api
data:
  priorities: |-
    10:
      - .*fast.*
    40:
      - .*prod.*
```

**GPU labeling on MachineSet**:
```yaml
spec:
  template:
    spec:
      metadata:
        labels:
          cluster-api/accelerator: nvidia-t4
```

**Key operational commands**:
```bash
oc create -f <filename>.yaml                                    # Deploy autoscaler
oc get MachineAutoscaler -n openshift-machine-api               # List machine autoscalers
oc delete MachineAutoscaler/<name> -n openshift-machine-api     # Disable machine autoscaler
oc delete ClusterAutoscaler/default                             # Disable cluster autoscaler
oc get machinesets.machine.openshift.io                         # List machine sets
```

## Relationships
- **Machine API Operator**: must be operational for autoscaling to work
- **MachineSets**: MachineAutoscaler targets a MachineSet; each MachineSet needs its own MachineAutoscaler
- **HPA (Horizontal Pod Autoscaler)**: complementary — HPA scales pods, cluster autoscaler scales infrastructure to support those pods
- **Pod Priority and Preemption**: `podPriorityThreshold` integrates with PriorityClass to define "best-effort" pods that don't trigger scaling
- **PodDisruptionBudgets**: restrictive PDBs prevent node removal during scale-down
- **Expanders** (LeastWaste, Priority, Random): control which MachineSet is chosen when scaling up

## Exam-Relevant Points
- ClusterAutoscaler API version is `autoscaling.openshift.io/v1`; MachineAutoscaler is `autoscaling.openshift.io/v1beta1`
- ClusterAutoscaler name must be `"default"` — only one per cluster
- MachineAutoscaler must be in namespace `openshift-machine-api`
- `minReplicas` can be set to `0` on AWS, GCP, Azure, RHOSP, and vSphere — **not** on other providers
- Do **not** set `minReplicas: 0` on the three default compute MachineSets created during IPI installation
- Default `utilizationThreshold` is `"0.5"` (must be expressed as a string)
- Default expander is `Random`
- `maxNodesTotal` must include control plane nodes in its count
- Disabling a MachineAutoscaler does **not** disable the ClusterAutoscaler
- Disabling the ClusterAutoscaler does **not** disable any MachineAutoscalers, but the MachineAutoscalers will have no effect without it
- GPU nodes require the `cluster-api/accelerator` label on the MachineSet, matching `gpus.type` in the ClusterAutoscaler
- Priority expander ConfigMap must be named `cluster-autoscaler-priority-expander` in `openshift-machine-api`; higher integer = higher priority
- Changing ClusterAutoscaler configuration causes it to **restart**
- Three expander strategies: **LeastWaste** (minimize idle CPU), **Priority** (user-defined), **Random** (default)

