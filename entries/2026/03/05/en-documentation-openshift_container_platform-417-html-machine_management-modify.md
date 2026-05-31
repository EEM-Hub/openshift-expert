---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/modifying-machineset
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-modify.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:10



## Overview
This page covers how to modify a compute machine set in OpenShift Container Platform 4.17 using the CLI. It explains the process of updating machine set configurations and rolling out changes by replacing existing machines with new ones that reflect the updated settings. Changes to a MachineSet CR only affect newly created machines, not existing ones.

## Key Concepts
- **MachineSet CR changes are not retroactive** — modifications only apply to machines created *after* the updated CR is saved; existing machines are unaffected.
- **Cloud provider changes are not synced** — changes made directly in the underlying cloud provider are not reflected in `Machine` or `MachineSet` CRs; always use the cluster-side resources.
- **Rolling replacement strategy** — to propagate changes, you scale up to double the replicas (creating new machines with updated config), then scale back down (deleting old machines).
- **Delete annotation** — marking machines with `machine.openshift.io/delete-machine="true"` ensures the old machines are prioritized for deletion when scaling down.
- **Router pod consideration** — never scale a compute machine set to `0` without first relocating router pods, since they are needed for cluster access (including the web console).
- **Machine API prerequisite** — the cluster must use the Machine API for these operations.
- All MachineSet resources live in the `openshift-machine-api` namespace.

## Commands and Syntax

**List compute machine sets:**
```bash
oc get machinesets.machine.openshift.io -n openshift-machine-api
```

**Edit a compute machine set:**
```bash
oc edit machinesets.machine.openshift.io <machine_set_name> -n openshift-machine-api
```

**List machines in a machine set:**
```bash
oc get machines.machine.openshift.io -n openshift-machine-api \
  -l machine.openshift.io/cluster-api-machineset=<machine_set_name>
```

**Annotate a machine for deletion:**
```bash
oc annotate machine.machine.openshift.io/<machine_name> \
  -n openshift-machine-api \
  machine.openshift.io/delete-machine="true"
```

**Scale up (double replicas to roll out new config):**
```bash
oc scale --replicas=4 machineset.machine.openshift.io <machine_set_name> \
  -n openshift-machine-api
```

**Scale down (return to original replicas, removes annotated machines):**
```bash
oc scale --replicas=2 machineset.machine.openshift.io <machine_set_name> \
  -n openshift-machine-api
```

**Verify new machine configuration:**
```bash
oc describe machine.machine.openshift.io <machine_name> -n openshift-machine-api
```

## Relationships
- **Manually scaling a compute machine set** — if only scaling without config changes, use the simpler manual scaling procedure (no delete annotations needed).
- **Machine lifecycle hooks** — deletion phase hooks can intercept machine deletion during scale-down.
- **Pod placement / scheduler** — modifying machine sets (e.g., adding labels) connects to controlling pod placement via node selectors and the scheduler.
- **Machine API** — this entire workflow depends on the Machine API; clusters not using it (e.g., some UPI installations) cannot use this procedure.

## Exam-Relevant Points
- The namespace for all MachineSet and Machine resources is `openshift-machine-api`.
- The full API resource name is `machinesets.machine.openshift.io` (not just `machinesets`).
- The annotation `machine.openshift.io/delete-machine="true"` marks a machine for preferential deletion.
- The rolling replacement pattern: annotate old machines → scale up to 2× → wait for new machines to reach `Running` → scale back down.
- MachineSet changes are **not retroactive** — this is a commonly tested concept.
- Never scale compute machine sets to `0` if router pods are deployed on those machines.
- Machine phases progress through: `Provisioning` → `Provisioned` → `Running` → `Deleting`.

