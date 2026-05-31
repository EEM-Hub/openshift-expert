---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/nodes
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-nodes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:19

## Overview

This page covers node management in OpenShift Virtualization, including node maintenance procedures, VM eviction strategies during maintenance/upgrades, VM run strategies that control restart behavior, CPU model labeling for scheduling, preventing node reconciliation, and handling failed node scenarios for VM failover.

## Key Concepts

- **Node Maintenance Operator (NMO)** is a standalone Operator (no longer shipped with OpenShift Virtualization), deployed from OperatorHub or CLI
- **NodeMaintenance CR** cordons the node and evicts all evictable pods; deleting the CR makes the node schedulable again — equivalent to `oc adm cordon` + `oc adm drain`
- **VMs require RWX PVCs** to be live migrated during maintenance
- **Eviction strategies** (VM-level and cluster-level):
  - `LiveMigrate` — default for multi-node clusters; does not interrupt workloads but **can block upgrades** if VM is non-migratable
  - `LiveMigrateIfPossible` — prioritizes upgrades over workload continuity
  - `None` — shuts down VMs; default for **single-node OpenShift (SNO)**
- **Non-migratable VMs with `LiveMigrate`** strategy will block node drains and upgrades — must use `LiveMigrateIfPossible` or `None`
- **Run strategies** (`spec.runStrategy`): `Always`, `RerunOnFailure`, `Manual`, `Halted`
  - `spec.runStrategy` and `spec.running` are **mutually exclusive**
  - `Always` = same as `running: true`; `Halted` = same as `running: false`
  - VMs with `Always` or `RerunOnFailure` are rescheduled on IPI clusters when node fails health check
- **Obsolete CPU models** — predefined list filtered from node labels; can add to list via `HyperConverged` CR but cannot remove from predefined list
- **CPU feature labeling** — base features of `minCPU` model (default: `Penryn`) are subtracted; only differentiating features get labels
- **skip-node annotation** — prevents `node-labeller` from reconciling a specific node

## Commands and Syntax

```bash
# Edit VM eviction strategy
oc edit vm <vm_name> -n <namespace>
# Then set spec.template.spec.evictionStrategy: LiveMigrateIfPossible

# Restart VM after eviction strategy change
virtctl restart <vm_name> -n <namespace>

# Edit cluster eviction strategy
oc edit hyperconverged kubevirt-hyperconverged -n openshift-cnv

# Skip node labeling
oc annotate node <node_name> node-labeller.kubevirt.io/skip-node=true

# Failed node procedure (bare metal)
oc adm cordon <node_name>
oc adm drain <node_name> --force=true
oc delete node <node_name>

# Verify VM failover
oc get vmis -A
```

**HyperConverged CR for obsolete CPUs:**
```yaml
apiVersion: hco.kubevirt.io/v1beta1
kind: HyperConverged
metadata:
  name: kubevirt-hyperconverged
  namespace: openshift-cnv
spec:
  obsoleteCPUs:
    cpuModels:
      - "<obsolete_cpu_1>"
    minCPUModel: "<minimum_cpu_model>"  # default: Penryn
```

## Relationships

- **Live Migration** — eviction strategies depend on live migration capability; VMs need RWX PVCs
- **Storage** — shared storage (RWX) is a prerequisite for non-disruptive maintenance
- **Machine Health Checks** — without them, VMs with `runStrategy: Always` are NOT automatically relocated from failed nodes
- **Bare Metal / IPI** — bare metal nodes are not ephemeral; maintenance is more involved than cloud
- **Workload Availability Operator** — related to remediation, fencing, and maintenance
- **HyperConverged CR** — central configuration for cluster-wide eviction strategy, CPU model settings

## Exam-Relevant Points

- **Default eviction strategy is `LiveMigrate`** for multi-node; `None` for SNO
- **Non-migratable VMs with `LiveMigrate` block upgrades** — must change to `LiveMigrateIfPossible` or `None`
- **`spec.runStrategy` and `spec.running` are mutually exclusive** — using both is invalid
- **Run strategy transitions**: `Halted` + `start` → `Always`; `Always` + `stop` → `Halted`
- **RWX PVC required** for live migration during maintenance
- **NMO is a standalone Operator** — not bundled with OpenShift Virtualization
- **Default minCPU model is `Penryn`** for CPU feature labeling
- **`oc adm drain --force=true`** needed for failed/offline nodes; power down hardware before proceeding to avoid data corruption on shared storage
- **After deleting a node**, it can rejoin on reboot unless fully decommissioned
- **`oc get vmis -A`** to verify failover created new VMIs on healthy nodes

