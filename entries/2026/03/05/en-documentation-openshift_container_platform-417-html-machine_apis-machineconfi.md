---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/machineconfigpool-machineconfiguration-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-machineconfi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:03



## Overview
The MachineConfigPool (MCP) resource (`machineconfiguration.openshift.io/v1`) defines a pool of nodes that share the same machine configuration in OpenShift. It uses label selectors to associate MachineConfig objects with groups of nodes, enabling rolling configuration updates across node pools with controls for availability and pausing.

## Key Concepts
- **MachineConfigPool** is a cluster-scoped resource (no namespace) that groups nodes sharing the same machine configuration
- **`machineConfigSelector`** — label selector that determines which MachineConfig objects apply to this pool
- **`nodeSelector`** — label selector that determines which nodes belong to this pool
- **`maxUnavailable`** — integer or percentage of nodes that can be unavailable during updates; defaults to 1; cannot be set to 0 (use `paused` instead); respects Pod Disruption Budgets (PDBs)
- **`paused`** — boolean that stops all changes to the pool, including generating new desiredMachineConfig and updating machines
- **`spec.configuration`** — the targeted (desired) MachineConfig for the pool; includes a `source` array listing all MachineConfig objects merged to produce it
- **`status.configuration`** — the current MachineConfig applied to the pool
- **Status counters**: `machineCount`, `readyMachineCount`, `updatedMachineCount`, `unavailableMachineCount`, `degradedMachineCount`
- **Condition types**: `Done`, `Updating`, `Failed` (with status `True`/`False`/`Unknown`)
- **`certExpirys`** — tracks certificate expiration data (bundle name, subject, expiry date)
- A node is **degraded** if applying configuration failed; **unavailable** if updating or NodeReady is false
- Compatibility level 1: stable within a major release for minimum 12 months or 3 minor releases

## Commands and Syntax
```bash
# List all MachineConfigPools
oc get machineconfigpools

# Get a specific MCP
oc get machineconfigpool <name> -o yaml

# Pause a pool to stop updates
oc patch machineconfigpool <name> --type merge -p '{"spec":{"paused":true}}'

# Unpause
oc patch machineconfigpool <name> --type merge -p '{"spec":{"paused":false}}'
```

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/machineconfiguration.openshift.io/v1/machineconfigpools` | GET (list), POST (create), DELETE (collection) |
| `/apis/machineconfiguration.openshift.io/v1/machineconfigpools/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/machineconfiguration.openshift.io/v1/machineconfigpools/{name}/status` | GET, PUT, PATCH |

## Relationships
- **MachineConfig** — MCPs select MachineConfigs via `machineConfigSelector`; multiple MachineConfigs are merged into a single rendered config
- **Nodes** — MCPs select nodes via `nodeSelector` using label matching
- **Machine Config Operator (MCO)** — controller that reconciles MCPs, renders configs, and rolls out updates
- **Pod Disruption Budgets** — drain operations during MCP updates respect PDBs (e.g., etcd quorum guards)
- Default pools: `master` and `worker` exist out of the box; custom pools can be created for specialized node roles

## Exam-Relevant Points
- `maxUnavailable` defaults to **1** and **cannot be set to 0** — use `paused: true` to stop updates
- MCP updates respect **Pod Disruption Budgets** even when maxUnavailable > 1
- `paused: true` stops **both** generating new desiredMachineConfig **and** updating machines
- A node is marked **degraded** when configuration application fails; **unavailable** when updating or NotReady
- The `source` field in configuration lists all MachineConfig objects that were merged into the rendered config
- Label selectors use standard Kubernetes `matchLabels` and `matchExpressions` (operators: `In`, `NotIn`, `Exists`, `DoesNotExist`)
- The API group is `machineconfiguration.openshift.io/v1` (cluster-scoped, no namespace)
- `spec.configuration` = desired state; `status.configuration` = current state — comparing these shows update progress

