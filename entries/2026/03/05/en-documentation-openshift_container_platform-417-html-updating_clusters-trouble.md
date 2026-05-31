---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/updating_clusters/troubleshooting-a-cluster-update
source: sources/en-documentation-openshift_container_platform-417-html-updating_clusters-trouble.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:11

## Overview
This page covers troubleshooting OpenShift Container Platform cluster updates, focusing on data gathering techniques: using `oc adm must-gather` for log collection, the Technology Preview `oc adm upgrade status` command for detailed update progress, and viewing ClusterVersion history to correlate cluster behavior changes with update events.

## Key Concepts
- **Cluster Version Operator (CVO)** records all updates made to a cluster as ClusterVersion history
- **ClusterVersion history** stores initial, minor, and z-stream version updates but has a size limit — oldest z-stream updates in previous minor versions are pruned when the limit is reached
- **`oc adm upgrade status`** is a **Technology Preview** command that provides detailed update progress beyond what `oc adm upgrade` offers; it is **read-only** and never alters cluster state
- The upgrade status output is divided into sections: **Control Plane**, **Worker Upgrade** (per worker pool), and **Update Health**
- Node update phases include: **Pending**, **Draining**, and assessment statuses like **Progressing**, **Outdated**
- Worker pool status tracks: Total, Available, Progressing, Outdated, Draining, Excluded, Degraded counts
- ClusterVersion history entries include: Completion Time, Image (sha256 digest), Started Time, State, Verified (boolean), and Version

## Commands and Syntax

```bash
# Gather cluster data for a support case
oc adm must-gather

# Enable the Technology Preview upgrade status command
export OC_ENABLE_CMD_UPGRADE_STATUS=true

# View detailed upgrade status (Tech Preview, works for clusters 4.12+)
oc adm upgrade status

# View ClusterVersion history
oc describe clusterversions/version
```

**Web Console path for ClusterVersion history:**
Administration → Cluster Settings → Details tab

## Relationships
- **`oc adm must-gather`** — the primary data collection tool, covered in detail under the Support/Gathering Data documentation
- **`oc adm upgrade`** — the standard upgrade command; `oc adm upgrade status` decouples and expands on its status reporting
- **ClusterVersion resource** — the central custom resource tracking cluster version state, managed by the CVO
- **MachineConfigPools** — worker pools shown in upgrade status (e.g., "worker", "infra") correspond to MachineConfigPool resources
- **Update channels** (candidate, fast, stable) — visible in ClusterVersion describe output

## Exam-Relevant Points
- `oc adm must-gather` is the command to collect cluster data for Red Hat support cases
- `oc adm upgrade status` requires setting `OC_ENABLE_CMD_UPGRADE_STATUS=true` environment variable (Technology Preview)
- `oc adm upgrade status` is read-only and safe to run — it never modifies cluster state
- `oc adm upgrade status` works on clusters from version **4.12** onward
- ClusterVersion history is viewed with `oc describe clusterversions/version`
- ClusterVersion history has a **size limit** — oldest z-stream updates in previous minor versions are pruned first
- History entries include a `Verified` field (true/false) indicating whether the release image signature was verified
- The web console path for update history is **Administration → Cluster Settings → Details tab**
- `cluster-admin` role is required to view ClusterVersion history

