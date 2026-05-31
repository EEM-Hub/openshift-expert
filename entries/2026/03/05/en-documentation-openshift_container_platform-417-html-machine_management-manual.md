---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/manually-scaling-machineset
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-manual.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:10

## Overview
This page covers how to manually scale compute machine sets in OpenShift Container Platform 4.17, including adding or removing machine instances, the prerequisites for using the Machine API, the specific commands and procedures for scaling, and the deletion policies that control which machines are removed when scaling down.

## Key Concepts
- **Compute machine sets** represent groups of compute machines (workers) managed by the Machine API
- Machine sets are named in the format `<clusterid>-worker-<aws-region-az>`
- All machine set resources live in the `openshift-machine-api` namespace
- The Machine API is only operational on **installer-provisioned infrastructure** (IPI) — user-provisioned infrastructure (UPI) does not have compute machine sets by default
- Clusters with infrastructure platform type `none` **cannot** use the Machine API, even if underlying hardware supports it — this cannot be changed post-install
- The machine controller **drains nodes by default** before removing them; a misconfigured PodDisruptionBudget can block this
- **Never scale worker machine sets to 0** unless router pods have been relocated first — router pods run on workers by default and are required for web console access

## Commands and Syntax

**Check platform type:**
```bash
oc get infrastructure cluster -o jsonpath='{.status.platform}'
```

**List compute machine sets:**
```bash
oc get machinesets.machine.openshift.io -n openshift-machine-api
```

**List compute machines:**
```bash
oc get machines.machine.openshift.io -n openshift-machine-api
```

**Mark a specific machine for deletion:**
```bash
oc annotate machines.machine.openshift.io/<machine_name> -n openshift-machine-api machine.openshift.io/delete-machine="true"
```

**Scale a machine set (imperative):**
```bash
oc scale --replicas=2 machinesets.machine.openshift.io <machineset> -n openshift-machine-api
```

**Scale a machine set (declarative YAML):**
```yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineSet
metadata:
  name: <machineset>
  namespace: openshift-machine-api
spec:
  replicas: 2
```

**Skip node draining:** annotate the machine with `machine.openshift.io/exclude-node-draining`

**Deletion policy configuration:**
```yaml
spec:
  deletePolicy: <Random|Newest|Oldest>
  replicas: <desired_replica_count>
```

## Relationships
- **Proxy configuration**: Scaling up machines outside `networking.machineNetwork[].cidr` requires adding them to the Proxy object's `noProxy` field
- **Machine lifecycle hooks**: Deletion phase has lifecycle hooks (covered in separate docs)
- **Modifying machine sets**: Changes beyond scaling (e.g., instance type, labels) are covered under "Modifying a compute machine set"
- **PodDisruptionBudgets**: Misconfigured PDBs can block machine deletion by preventing node drain
- **Router/Ingress**: Router pods on workers create a dependency — must relocate before scaling workers to zero

## Exam-Relevant Points
- Machine sets and machines are in the `openshift-machine-api` namespace — this is commonly tested
- The API group is `machine.openshift.io/v1beta1` and resources use `machinesets.machine.openshift.io`
- Three deletion policies: **Random** (default), **Newest**, **Oldest**
- The annotation `machine.openshift.io/delete-machine=true` overrides any deletion policy to prioritize a specific machine for deletion
- The annotation `machine.openshift.io/exclude-node-draining` skips the drain step
- Platform type `none` = no Machine API, and this is **immutable** post-install
- Machine API requires **cluster-admin** privileges
- UPI installations do **not** have compute machine sets
- Do **not** scale workers to 0 without relocating router pods first

