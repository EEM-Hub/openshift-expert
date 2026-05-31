---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/machine-phases-lifecycle
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-machin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:09

## Overview
Machines in OpenShift Container Platform follow a defined lifecycle with specific phases (Provisioning, Provisioned, Running, Deleting, Failed). Understanding these phases helps operators verify procedure completion and troubleshoot issues. The lifecycle is consistent across all supported cloud providers.

## Key Concepts
- **Machine phases** are basic representations of machine state at a point in time
- **Five phases exist:**
  - **Provisioning** — request made, no instance/provider ID/address yet
  - **Provisioned** — instance created by cloud provider, has provider ID or address, but not yet a node (`status.nodeRef` not populated)
  - **Running** — Ignition completed, CSR approved by cluster machine approver, machine is now a node (`status.nodeRef` populated)
  - **Deleting** — marked for deletion (`DeletionTimestamp` set), still present in API
  - **Failed** — unrecoverable problem (e.g., cloud provider deleted the instance)
- The transition from Provisioned to Running involves: Ignition processing → kubelet issues CSR → cluster machine approver approves CSR
- Machines live in the `openshift-machine-api` namespace
- Machine objects use API version `machine.openshift.io/v1beta1`, kind `Machine`

## Commands and Syntax
```bash
# List all machines and their phases
oc get machine -n openshift-machine-api
```
Output includes columns: NAME, PHASE, TYPE, REGION, ZONE, AGE.

To check phase via web console: **Compute → Machines → [machine name] → YAML tab** → look at `status.phase`.

## Relationships
- **Machine Sets** — manage machines; trigger provisioning on scale-up, mark machines for deletion on scale-down
- **Cluster Autoscaler** — can trigger both provisioning (scale up) and deletion (scale down)
- **Machine Health Checks** — can trigger replacement of unhealthy machines
- **Ignition** — configuration system that runs during Provisioned→Running transition
- **CSR Approval** — cluster machine approver must approve kubelet CSR before machine becomes a node
- **Lifecycle Hooks** — can interrupt the deletion phase (covered separately)
- **Node objects** — created when machine enters Running; deleted by machine controller during Deleting phase
- Annotation `machine.openshift.io/delete-machine` marks a machine for deletion

## Exam-Relevant Points
- Know all five machine phases and what distinguishes each
- The namespace for machines is `openshift-machine-api`
- The command to list machines is `oc get machine -n openshift-machine-api`
- The CSR must be approved by the **cluster machine approver** before a machine becomes a node
- `status.nodeRef` is populated only in the Running phase
- `DeletionTimestamp` is set when a machine enters the Deleting phase
- Five triggers for machine deletion: `oc delete machine`, delete annotation, machine set scale-down, autoscaler, machine health check
- Three triggers for machine provisioning: manual machine set scale, autoscaler scale, replacement of failed/deleted machine
- The machine controller handles both removing the cloud instance and deleting the Node object during deletion
- The Failed phase indicates an **unrecoverable** problem

