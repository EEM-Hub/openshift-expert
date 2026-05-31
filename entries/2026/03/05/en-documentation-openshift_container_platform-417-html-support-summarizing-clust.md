---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/summarizing-cluster-specifications
source: sources/en-documentation-openshift_container_platform-417-html-support-summarizing-clust.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:06

## Overview
This page describes how to summarize OpenShift Container Platform cluster specifications using the `clusterversion` resource. It covers two levels of detail: a quick status check and a detailed specification summary including update history.

## Key Concepts
- The **ClusterVersion** resource (`config.openshift.io/v1`) is the central object that tracks the cluster's version, availability, and update state.
- The ClusterVersion object is a cluster-scoped resource (no namespace).
- It contains fields for: current version, available updates, update history (with start/completion times and state), release image references (SHA-pinned), and associated errata URLs.
- The `PROGRESSING` field indicates whether an update is currently in progress.
- The `AVAILABLE` field indicates whether the cluster is available.
- Update history entries track `State` (e.g., `Completed`), `Verified` status, and the exact release image digest.

## Commands and Syntax
```bash
# Quick summary: version, availability, progressing status, uptime
oc get clusterversion

# Detailed summary: full spec, update availability, update history
oc describe clusterversion
```

**Prerequisites:** `cluster-admin` role and `oc` CLI installed.

## Relationships
- **Cluster Updates/Upgrades**: The ClusterVersion object is central to the OTA (over-the-air) update mechanism; update channels and upgrade paths are managed through it.
- **Cluster Operators**: ClusterVersion is managed by the Cluster Version Operator (CVO), which reconciles all cluster operators.
- **Support/Troubleshooting**: Querying ClusterVersion is a first step in diagnosing cluster issues — confirms version, update state, and history.
- **Release Images**: References container images from `quay.io/openshift-release-dev/ocp-release`, pinned by SHA digest.

## Exam-Relevant Points
- `oc get clusterversion` is the command to quickly check cluster version and status.
- `oc describe clusterversion` provides detailed update history and available updates.
- The resource name is always `version` (there is only one ClusterVersion object per cluster).
- Requires `cluster-admin` privileges to query.
- The API group is `config.openshift.io/v1`, Kind is `ClusterVersion`.

