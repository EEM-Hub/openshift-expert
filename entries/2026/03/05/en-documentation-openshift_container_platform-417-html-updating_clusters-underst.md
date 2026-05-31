---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/updating_clusters/understanding-openshift-updates-1
source: sources/en-documentation-openshift_container_platform-417-html-updating_clusters-underst.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:12

## Overview

This page covers the OpenShift Container Platform 4 update mechanism, explaining how clusters are updated from one version to another. It details the roles of the Cluster Version Operator (CVO), OpenShift Update Service (OSUS), and Machine Config Operator (MCO), along with update channels, the ClusterVersion resource, update availability evaluation, and the overall lifecycle of a cluster update.

## Key Concepts

- **Single-operation updates**: OCP 4 clusters can be updated via the web console or `oc` CLI in a single operation
- **OpenShift Update Service (OSUS)**: Public service that serves a graph of update possibilities; clusters connect to it by default to discover valid update targets
- **Cluster Version Operator (CVO)**: Primary orchestrator of the update process; retrieves the target release image, applies manifests in stages called **Runlevels**, and monitors convergence
- **Machine Config Operator (MCO)**: Updates the OS and configuration of every node after the control plane is updated; manages systemd, CRI-O, Kubelet, kernel, NetworkManager
- **Release image**: Contains manifest files for all cluster components that form a specific OCP version
- **Runlevels**: Separate stages in which the CVO applies manifests; it only proceeds when all manifests and Operators in the active Runlevel reach a stable condition
- **ClusterVersion resource**: The CR that holds desired update state (`spec`) and current state (`status`); administrators should not modify it directly — use `oc` or web console instead
- **Conditional updates**: Updates that are available but not recommended due to known risks applicable to the cluster
- **Update channels** (promotion order):
  - `candidate` — initial release landing
  - `fast` — after successful final testing; fully supported with errata published
  - `stable` — after a delay from `fast` (1-2 weeks for z-streams; 45-90 days for new minor versions)
  - `eus` — promoted simultaneously with `stable`; used for Control Plane Only updates
- **fast vs stable**: Identical support level; only difference is the time delay before appearing on `stable`
- **Rolling back is NOT supported** — only forward updates; contact Red Hat support if an update fails
- **MCO node update behavior**: Cordons nodes per `maxUnavailable` (default: `1`), updates alphabetically by zone (oldest first within a zone), then reboots
- **maxUnavailable warning**: Default is `1` for all machine config pools; do NOT set to `3` for the control plane pool
- **RHEL worker nodes**: MCO does not update the kubelet on RHEL machines; the OpenShift API must be updated on those machines first

## Cluster Operator Condition Types

- **Available**: Operator is functional; `False` means admin intervention needed
- **Progressing**: Operator is actively rolling out changes (not reported `True` during reconciliation of known state)
- **Degraded**: Persistent mismatch between current and required state; does NOT cause workload failure while Available is True
- **Upgradeable**: Whether the Operator is safe to update; when `False`, only minor updates are blocked (can be forced)

## ClusterVersion Condition Types

- **Failing**: Cluster cannot reach desired state; admin intervention required
- **Invalid**: ClusterVersion has an error preventing action
- **RetrievedUpdates**: Whether available updates have been fetched from upstream (`True`/`False`/`Unknown`)
- **ReleaseAccepted**: Requested release payload loaded successfully (image verification + precondition checks passed)
- **ImplicitlyEnabledCapabilities**: Capabilities are enabled that user didn't explicitly request; CVO won't disable them if previously managed

## Commands and Syntax

```bash
# View available updates (recommended only)
oc adm upgrade

# View all available updates including those with known issues
oc adm upgrade --include-not-recommended

# Inspect raw availability data from ClusterVersion
oc get clusterversion version -o json | jq '.status.availableUpdates'

# Inspect conditional updates
oc get clusterversion version -o json | jq '.status.conditionalUpdates'

# View current cluster version and channel info
oc adm upgrade   # (header output shows version, channel, available channels)
```

## Relationships

- **CVO → OSUS**: CVO queries OSUS to discover valid update paths based on current version and channel
- **CVO → Release Image**: CVO retrieves target release image from Quay registry and applies its manifests
- **CVO → Cluster Operators**: CVO applies manifests to Operators and monitors their condition types for convergence
- **MCO → Nodes**: After control plane is updated, MCO updates node OS/config and reboots
- **OLM-managed Operators**: Follow a separate update process from cluster Operators (different lifecycle)
- **Channels → Update Strategy**: Channel selection determines which update edges OSUS recommends
- **ClusterVersion CR → CVO**: Central interface between administrators and the update system

## Exam-Relevant Points

- The CVO is the primary component orchestrating updates; it applies manifests in **Runlevels** and waits for stability before proceeding
- Update channel promotion order: `candidate` → `fast` → `stable` (+ `eus` simultaneous with `stable`)
- `fast` and `stable` have **identical support levels**; the only difference is the time delay
- **Rollback is not supported** — only forward updates
- `maxUnavailable` defaults to `1`; **never set it to `3` for control plane pools**
- MCO updates nodes alphabetically by zone, oldest first; cordons and reboots one at a time by default
- `oc adm upgrade --include-not-recommended` shows conditional updates with known risks
- ClusterOperator condition `Degraded` does **not** cause workload failure as long as `Available` is `True`
- When `Upgradeable` is `False`, the CVO prevents minor version updates unless forced
- RHEL worker nodes require manual OpenShift API update before MCO can update the kubelet
- Do **not** directly modify the `ClusterVersion` object — use `oc` CLI or web console
- Release artifacts are hosted in **Quay** as container images

