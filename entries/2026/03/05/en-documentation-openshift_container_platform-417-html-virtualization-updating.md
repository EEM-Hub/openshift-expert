---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/updating
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-updating.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:22

## Overview

This page covers the process of updating OpenShift Virtualization, including update channels, approval strategies, workload update methods (LiveMigrate and Evict), monitoring update status, and the special procedures required for Control Plane Only (EUS-to-EUS) updates. It details how OLM manages the operator lifecycle and how virtual machine workloads are handled during updates.

## Key Concepts

- **Update channel**: Determines which version OpenShift Virtualization updates to; **stable** is recommended
- **Approval strategy**: Controls whether updates are automatic or manual; **Automatic** is recommended
- OpenShift Virtualization minor versions must match OpenShift Container Platform minor versions (e.g., 4.17 on 4.17)
- **OLM (Operator Lifecycle Manager)** manages the OpenShift Virtualization Operator lifecycle
- Minor version updates for OpenShift Virtualization only become available after updating OCP to that minor version
- Updates do **not** interrupt network connections; data volumes and PVCs are preserved
- VMs using **hostpath provisioner storage** cannot be live migrated and may block cluster updates
- **Workload update methods**: `LiveMigrate` (default, non-disruptive) and `Evict` (disruptive, shuts down VMI pods)
- Each VMI has a `virt-launcher` pod running `libvirt` to manage the VM process
- Migration timeout: 5 minutes if `Unschedulable`, 15 minutes for any other pending reason
- Only the 5 most recent migration attempts are kept in buffer
- **EUS (Extended Update Support)**: Every even-numbered minor version; cannot skip odd versions
- OpenShift Virtualization 4.17 is based on **RHEL 9**; live migration from RHEL 8 to RHEL 9 nodes is supported
- Default machine type changed to `pc-q35-rhel9.<y>.0`; existing VMs are **not** automatically changed
- `OutdatedVirtualMachineInstanceWorkloads` alert fires when outdated virt-launcher pods exist

## Commands and Syntax

**Monitor update status (CSV phase):**
```bash
oc get csv -n openshift-cnv
```

**Monitor aggregated conditions:**
```bash
oc get hyperconverged kubevirt-hyperconverged -n openshift-cnv \
  -o=jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.message}{"\n"}{end}'
```

**View outdated VMI workloads:**
```bash
oc get vmi -l kubevirt.io/outdatedLauncherImage --all-namespaces
```

**Check outdated workload count:**
```bash
oc get kv kubevirt-kubevirt-hyperconverged -o json -n openshift-cnv | jq .status.outdatedVirtualMachineInstanceWorkloads
```

**Record current workload update methods:**
```bash
oc get kv kubevirt-kubevirt-hyperconverged -n openshift-cnv \
  -o jsonpath='{.spec.workloadUpdateStrategy.workloadUpdateMethods}'
```

**Disable workload updates (for EUS updates):**
```bash
oc patch hyperconverged kubevirt-hyperconverged -n openshift-cnv \
  --type json -p '[{"op":"replace","path":"/spec/workloadUpdateStrategy/workloadUpdateMethods", "value":[]}]'
```

**Configure workload update strategy (HyperConverged CR):**
```yaml
spec:
  workloadUpdateStrategy:
    workloadUpdateMethods:
    - LiveMigrate
    - Evict
    batchEvictionSize: 10
    batchEvictionInterval: "1m0s"
```

**Workaround for hostpath provisioner VMs blocking updates:**
Set `evictionStrategy: None` and `runStrategy: Always` on the VM.

**Check version after update:**
```bash
oc get hyperconverged kubevirt-hyperconverged -n openshift-cnv -o json | jq ".status.versions"
```

## Relationships

- **OLM / Marketplace Operator**: Manages operator installation and updates; approval strategies are OLM concepts applicable to all operators
- **HyperConverged CR** (`openshift-cnv` namespace): Central configuration for OpenShift Virtualization behavior including workload updates and live migration config
- **Live Migration**: Must be enabled in the cluster before using `LiveMigrate` workload update method; configured via `spec.liveMigrationConfig` in HyperConverged CR
- **Machine Config Pools**: Must be paused for worker nodes during Control Plane Only (EUS-to-EUS) updates
- **RHCOS / RHEL versions**: RHCOS upgrades (e.g., to RHEL 9.4 in OCP 4.16) require all virt-launcher pods to match the same RHEL version
- **EUS update path**: Ties into OCP cluster update strategy; OCP must update first, then OpenShift Virtualization follows

## Exam-Relevant Points

- Recommended settings: **stable** channel + **Automatic** approval strategy
- OpenShift Virtualization version **must match** OCP version (e.g., both 4.17)
- You **cannot** update OpenShift Virtualization to the next minor version without first updating OCP
- `LiveMigrate` is the **default** and only enabled workload update method; `Evict` must be explicitly added
- VMs with hostpath provisioner storage **cannot live migrate** — workaround: set `evictionStrategy: None`
- The namespace for OpenShift Virtualization is `openshift-cnv`
- For EUS-to-EUS updates: (1) pause worker MCP, (2) disable workload updates, (3) update OCP to odd version, (4) update OpenShift Virt, (5) update OCP to target EUS, (6) update OpenShift Virt again, (7) re-enable workload updates, (8) unpause MCP
- Successful update conditions: `ReconcileComplete=True`, `Available=True`, `Progressing=False`, `Degraded=False`, `Upgradeable=True`
- Most automatic updates complete within **15 minutes**
- VM `machineType` is **not** automatically changed during updates; VM must be shut down before changing it
- To disable automatic workload updates: set `workloadUpdateMethods: []`

