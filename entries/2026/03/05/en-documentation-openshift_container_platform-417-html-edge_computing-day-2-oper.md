---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/day-2-operations-for-telco-core-cnf-clusters
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-day-2-oper.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:01

## Overview

This page covers Day 2 operations for telco core Cloud-Native Network Function (CNF) clusters on OpenShift Container Platform, with heavy focus on cluster update procedures. It details three update scenarios (Control Plane Only, y-stream, and z-stream updates), API compatibility verification, MachineConfigPool-based staged rollouts, firmware compatibility, layered product verification, and the complete update execution workflow including pre-checks, performing the update, and post-update verification.

## Key Concepts

- **Day 2 operations** for telco core CNF clusters include: updating, troubleshooting/maintaining, observability, and security
- **Extended Update Support (EUS)** is available on all even-numbered minor releases (e.g., 4.14, 4.16); update paths exist between EUS releases
- **Control Plane Only updates** (formerly "EUS-to-EUS") are only viable between even-numbered minor versions
- **Version skew**: Kubernetes APIs evolve over time; each Operator supports specific API versions that may be deprecated across releases
- **Backport policy**: A bug must be fixed in 4.16.z before it can be fixed in 4.15.z — the update graph prevents updates to chronologically older releases even if the minor version is greater (e.g., 4.15.24 → 4.16.2 is blocked)
- **MachineConfigPool (mcp) groups**: Used to divide worker nodes into groups of ~8-10 nodes for staged rolling updates; nodes can be paused/unpaused independently
- **AdminAckRequired gate**: When updating across y-streams that remove Kubernetes APIs, an admin acknowledgment is required before the update proceeds
- **Firmware updates** are NOT part of the OCP update process — they are the customer's responsibility and should be tested separately
- **Canary rollout strategy**: Update one mcp group first, let it run for a day to verify CNF compatibility, then proceed with remaining groups
- **MaxUnavailable**: Can be set up to 50% in an mcp CR if CNF pods can handle being rescheduled across nodes
- New EUS/stable channel update paths aren't available until 45-90 days after initial GA of a minor release; use `fast` channel for early testing

## Commands and Syntax

```bash
# Check available z-stream updates
oc adm upgrade

# Check current update channel
oc get clusterversion -o=jsonpath='{.items[*].spec}' | jq

# Change update channel (examples)
oc adm upgrade channel eus-4.16
oc adm upgrade channel stable-4.15
oc adm upgrade channel fast-4.16

# List installed Operators (verify layered product compatibility)
oc get csv -A

# Review MachineConfigPool groups
oc get mcp

# Create custom mcp group label on a node
oc label node worker-0 node-role.kubernetes.io/mcp-group-1=""

# Pause an mcp group (prevent updates/reboots)
oc patch mcp/mcp-group-1 --type merge --patch '{"spec":{"paused":true}}'

# Unpause an mcp group
oc patch mcp/mcp-group-1 --type merge --patch '{"spec":{"paused":false}}'

# Acknowledge admin gate for API removals
oc -n openshift-config patch cm admin-acks --patch '{"data":{"ack-<version>-kube-<kube-version>-api-removals-in-<next-version>":"true"}}' --type=merge

# Start the update to a specific version
oc adm upgrade --to=<version>

# Monitor update progress
oc adm upgrade  # check overall status
oc get mcp      # check MachineConfigPool status
oc get nodes    # check node status

# Check ClusterOperator status
oc get co

# Check for degraded operators
oc get co | grep -i degraded
```

## Relationships

- **Update channels**: `candidate` → `fast` → `stable` → `eus` (progression of stability); production clusters should use `stable` or `eus`
- **Kubernetes version skew policy**: Directly impacts which OCP versions can coexist and the order of component updates
- **OLM (Operator Lifecycle Manager)**: Operators installed via OLM must be independently verified for compatibility with the target OCP version
- **MachineConfig / MCO (Machine Config Operator)**: Drives the node-level update and reboot process; mcp groups control rollout staging
- **Cincinnati / Update Graph**: Backend service that determines valid update paths between releases
- **Telco CNF workloads**: The entire update strategy is designed around maintaining CNF application availability — data plane and control plane worker roles are separated for this reason
- **Firmware management**: Separate from OCP updates but must be validated against both current and target OCP versions
- **Observability**: Monitoring tools are used for post-update health verification

## Exam-Relevant Points

- **Control Plane Only updates work only between even-numbered minor versions** (e.g., 4.14 → 4.16)
- The command to check available updates is `oc adm upgrade`
- The command to change channels is `oc adm upgrade channel <channel-name>`
- **AdminAckRequired** is a common gate that blocks y-stream updates when Kubernetes APIs are being removed — requires manual acknowledgment
- **MachineConfigPool pausing** is the mechanism to control when worker nodes reboot during updates — `spec.paused: true/false`
- Worker nodes should be divided into mcp groups of **~8-10 nodes** for staged rollouts
- **Backport policy**: You cannot update from 4.15.24 to 4.16.2 — the target z-stream must contain all patches from the source z-stream
- **Firmware updates are NOT part of OCP updates** — they are customer-managed
- Verify layered product/Operator compatibility with `oc get csv -A` before updating
- New EUS/stable channel paths are available **45-90 days after GA**; use `fast` channel for early testing
- `oc get mcp` shows update status per pool: UPDATED, UPDATING, DEGRADED columns
- For z-stream updates, you do **not** need to change the channel
- The **Operator Update Information Checker** tool helps determine Operator compatibility across OCP versions

