---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/working-with-nodes
source: sources/en-documentation-openshift_container_platform-417-html-nodes-working-with-nodes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:59



## Overview
This page covers day-to-day node management operations in OpenShift Container Platform 4.17, including viewing node status, listing pods on nodes, monitoring resource usage, evacuating pods, marking nodes as (un)schedulable, managing node labels, configuring kubelet parameters via `KubeletConfig` CRs, deleting nodes, and setting node-level sysctls via `MachineConfig`.

## Key Concepts
- **Node objects** are API representations of actual node hosts; the control plane validates nodes via health checks using these objects
- **Node conditions**: `Ready`, `DiskPressure`, `MemoryPressure`, `PIDPressure`, `OutOfDisk`, `NetworkUnavailable`, `NotReady`, `SchedulingDisabled`
- **`NotReady`** status occurs when an underlying component (container runtime, network) has issues
- **`Ready` condition**: `true` = healthy; `false` = unhealthy; `unknown` = no heartbeat for `node-monitor-grace-period` (default 40 seconds)
- **Capacity vs Allocatable**: Capacity is total node resources; Allocatable is what's available for pods (after system reservations)
- **Evacuating pods**: Only pods backed by a replication controller are moved; bare pods are unaffected by default
- **Cordoning** marks a node unschedulable without evicting existing pods; **draining** evicts pods and marks unschedulable
- **Pod eviction** respects `PodDisruptionBudget`; use `--ignore-daemonsets` and `--delete-emptydir-data` flags as needed
- The **control plane label** (`node-role.kubernetes.io/master`) is NOT automatically added to new/updated master nodes — must be added manually
- **KubeletConfig CR** applies kubelet configuration changes to nodes via `MachineConfigPool` selectors
- Node labels use the format `<key>=<value>` and can use `kubernetes.io/` or `node.openshift.io/` prefixes
- The default max pods per node is **250**
- Container runtime in OCP is **CRI-O** (not Docker)
- Nodes run **Red Hat Enterprise Linux CoreOS (RHCOS)**

## Commands and Syntax

```bash
# List all nodes
oc get nodes
oc get nodes -o wide          # additional info (IP, OS, runtime)

# Describe a specific node
oc describe node <node>

# View CPU/memory usage (requires metrics + cluster-reader role)
oc adm top nodes
oc adm top node --selector='node-role.kubernetes.io/worker='

# List pods on a specific node
oc get pod --all-namespaces --field-selector=spec.nodeName=<nodename>
oc get pod --selector=<label>
oc get pod -l kubernetes.io/os=linux

# Cordon (mark unschedulable) / Uncordon
oc adm cordon <node>
oc adm uncordon <node>

# Drain (evacuate pods)
oc adm drain <node>
oc adm drain <node> --force=true                     # force delete bare pods
oc adm drain <node> --grace-period=-1                 # wait indefinitely
oc adm drain <node> --ignore-daemonsets=true           # ignore DaemonSet pods
oc adm drain <node> --delete-emptydir-data=true        # delete emptyDir data
oc adm drain <node> --pod-selector=<label>             # drain only matching pods
oc adm drain <node> --dry-run=true                     # preview without action

# Add/update labels
oc label node <node> <key>=<value>
oc label node <node> <key>=<value> --overwrite

# Delete a node
oc delete node <node>

# Apply KubeletConfig (via CR)
# Example: set maxPods to 500
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: set-max-pods
spec:
  machineConfigPoolSelector:
    matchLabels:
      custom-kubelet: set-max-pods
  kubeletConfig:
    maxPods: 500

# Set sysctls via MachineConfig (e.g., vm.overcommit_memory)
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-worker-sysctl
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      files:
      - path: /etc/sysctl.d/99-custom.conf
        contents:
          source: data:,vm.overcommit_memory%3D1
```

## Relationships
- **MachineConfigPool**: KubeletConfig CRs select nodes via `machineConfigPoolSelector`; MachineConfig sets OS-level configuration
- **Machine Config Operator (MCO)**: Annotations like `machineconfiguration.openshift.io/currentConfig` and `state: Done` show MCO convergence status
- **Replication Controllers / ReplicaSets / Deployments**: Pod evacuation only works for controller-backed pods
- **PodDisruptionBudget**: Respected during drain operations
- **DaemonSets**: DaemonSet pods are not evicted unless `--ignore-daemonsets` is used
- **Metrics / Monitoring**: `oc adm top` requires metrics stack (Prometheus adapter) to be installed
- **RBAC**: Viewing usage stats requires `cluster-reader` permission
- **Topology labels** (`topology.kubernetes.io/region`, `topology.kubernetes.io/zone`) connect to scheduling and storage topology awareness

## Exam-Relevant Points
- `oc adm cordon` marks unschedulable; `oc adm uncordon` re-enables scheduling; `oc adm drain` evicts pods
- The correct order for maintenance: **cordon first, then drain**, then perform maintenance, then **uncordon**
- `oc adm drain` with `--ignore-daemonsets=true` is required when DaemonSet-managed pods exist on the node
- `oc adm top nodes` requires **cluster-reader** permission and **metrics** installed
- Default `node-monitor-grace-period` is **40 seconds** — after this, node status becomes `Unknown`
- Default max pods per node: **250**
- The control plane label must be **manually applied** to master nodes
- `oc label node <node> <key>=<value> --overwrite` is needed to change an existing label
- `KubeletConfig` CRs are the supported way to modify kubelet parameters; direct kubelet config editing is not supported
- `--delete-emptydir-data=true` is needed when draining nodes with pods using `emptyDir` volumes
- Node deletion: first cordon + drain, then `oc delete node <node>`
- `--field-selector=spec.nodeName=<node>` is used to list all pods on a specific node across all namespaces

