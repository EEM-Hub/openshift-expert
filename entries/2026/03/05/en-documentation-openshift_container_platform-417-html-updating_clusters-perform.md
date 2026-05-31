---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/updating_clusters/performing-a-cluster-update
source: sources/en-documentation-openshift_container_platform-417-html-updating_clusters-perform.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:10

## Overview

This page covers the procedures for performing OpenShift Container Platform cluster updates (minor version and patch updates) using both the CLI (`oc`) and the web console. It details prerequisites, the step-by-step update process, how to monitor update status, handle conditional updates, manage MachineHealthCheck resources during updates, and special considerations for single-node OpenShift (SNO) clusters.

## Key Concepts

- **Cluster Version Operator (CVO)**: Reports status of blocking components during updates and reconciles the update process. It drives the overall cluster update.
- **Update channels**: Control which updates are available. Types include `stable-*`, `fast-*`, `candidate-*`, and `eus-*` (Extended Update Support). Production clusters must use `stable-*`, `eus-*`, or `fast-*`.
- **Conditional updates**: Updates that may have known risks for certain clusters. Viewable with `--include-not-recommended` and overridable with `--allow-not-recommended`.
- **MachineHealthCheck (MHC)**: Must be paused before updating to prevent nodes from being rebooted as "unhealthy" during the update process. Resumed after the update completes.
- **Machine Config Pools (MCPs)**: Must be running and not paused during updates (unless doing a canary rollout). Nodes in paused MCPs are skipped.
- **Rolling back is not supported**: If an update fails, contact Red Hat support rather than attempting a rollback.
- **`unsupportedConfigOverrides`**: Must be removed before updating — they are unsupported and can block updates.
- **`Upgradeable=False` conditions**: Must be resolved before minor version updates; patch updates within the current minor version are still allowed.
- **PodDisruptionBudget (PDB)**: Can block node draining during updates if `minAvailable` is set to 1 and multiple nodes reboot.
- **OpenShift Update Service (OSUS)**: Optional local update server that can replace the default upstream (`https://api.openshift.com/api/upgrades_info/v1/graph`).

## Commands and Syntax

```bash
# View available updates
oc adm upgrade

# Set update channel
oc adm upgrade channel <channel>
oc adm upgrade channel stable-4.17

# Apply update (latest)
oc adm upgrade --to-latest=true

# Apply update (specific version)
oc adm upgrade --to=<version>

# View conditional/not-recommended updates
oc adm upgrade --include-not-recommended

# Override and apply a not-recommended update
oc adm upgrade --allow-not-recommended --to <version>

# Check update status (Technology Preview)
export OC_ENABLE_CMD_UPGRADE_STATUS=true
oc adm upgrade status

# List MachineHealthChecks
oc get machinehealthcheck -n openshift-machine-api

# Pause a MachineHealthCheck
oc -n openshift-machine-api annotate mhc <mhc-name> cluster.x-k8s.io/paused=""

# Resume a MachineHealthCheck
oc -n openshift-machine-api annotate mhc <mhc-name> cluster.x-k8s.io/paused-

# Change update server (OSUS)
oc patch clusterversion/version --patch '{"spec":{"upstream":"<update-server-url>"}}' --type=merge

# Verify node versions after update
oc get nodes
```

## Relationships

- **RBAC / Authentication**: Requires `cluster-admin` privileges to perform updates.
- **etcd backup/restore**: etcd backup is a prerequisite; needed if update fails (though rollback is not officially supported).
- **Operator Lifecycle Manager (OLM)**: All OLM-managed Operators must be updated to compatible versions before a cluster update.
- **Machine Config Operator (MCO)**: Machine config changes during updates may trigger node reboots; MCPs must be unpaused.
- **CSI volume snapshots**: Recommended backup for persistent volumes before updates.
- **Update channels and releases**: Channel selection directly controls available update paths.
- **Control Plane Only updates**: A related update strategy for EUS-to-EUS upgrades (referenced but covered elsewhere).
- **Canary rollout strategy**: Uses paused MCPs to stage worker node updates incrementally.

## Exam-Relevant Points

- **`oc adm upgrade`** is the primary CLI command for viewing and applying updates.
- **Prerequisites checklist**: etcd backup, CSI snapshot, OLM Operators updated, MCPs unpaused, `Upgradeable=False` conditions resolved, MHCs paused.
- **RHEL 7 workers cannot be updated in-place** — they must be replaced with RHEL 8 or RHCOS workers.
- **`--force` flag is heavily discouraged** — it bypasses release verification and precondition checks.
- **Pause MHC annotation**: `cluster.x-k8s.io/paused=""` (add to pause, remove trailing `-` to resume).
- **MHC resources live in the `openshift-machine-api` namespace**.
- **Production channels**: Only `stable-*`, `eus-*`, or `fast-*` are supported for production.
- **Single-node OpenShift (SNO) updates** require downtime; no MHC pause needed; node draining is skipped; no automatic rollback on failure.
- **`oc adm upgrade status`** is a Technology Preview command requiring `OC_ENABLE_CMD_UPGRADE_STATUS=true`; works on clusters 4.12+.
- **Rollback is not supported** — contact Red Hat support if an update fails.
- **Verify node versions** with `oc get nodes` after minor version updates before deploying workloads relying on new features.
- **Changing update server**: Patch `clusterversion/version` with new `upstream` URL for OSUS.

