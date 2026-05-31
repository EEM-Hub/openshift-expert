---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/getting-support
source: sources/en-documentation-openshift_container_platform-417-html-support-getting-support.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:05

## Overview
This page describes how to get technical support for OpenShift Container Platform, including using the Red Hat Customer Portal, searching the Red Hat Knowledgebase for existing solutions, and the detailed procedure for submitting a support case to Red Hat Support.

## Key Concepts
- **Red Hat Customer Portal** (`access.redhat.com`) — primary hub for support, knowledgebase articles, and documentation
- **Red Hat Knowledgebase** — searchable repository of articles, solutions, product documentation, and videos covering best practices, configuration, and known-issue remediation
- **OpenShift Cluster Manager Insights** (`console.redhat.com/openshift`) — identifies cluster issues and suggests resolutions
- **Cluster ID** — unique identifier for a cluster, required when filing support cases
- **`oc adm must-gather`** — recommended diagnostic data collection tool; output should be attached to support cases

## Commands and Syntax

**Get Cluster ID via CLI:**
```bash
oc get clusterversion -o jsonpath='{.items[].spec.clusterID}{"\n"}'
```

**Get Cluster ID via Web Console:**
- Navigate to **Home → Overview → Details → Cluster ID**

**Open support case from Web Console:**
- **(?) Help → Open Support Case** (auto-fills Cluster ID)

## Relationships
- **Must-gather** — the `oc adm must-gather` command is the standard diagnostic bundle referenced here; detailed in the troubleshooting/gathering data documentation
- **Insights / Remote Health Monitoring** — Insights in OpenShift Cluster Manager connects to the connected-clusters remote health monitoring feature
- **Subscriptions** — filing a support case requires a Red Hat Standard or Premium subscription
- **RBAC** — submitting a case requires `cluster-admin` role access to gather necessary cluster data

## Exam-Relevant Points
- The command to retrieve a cluster's unique ID is `oc get clusterversion -o jsonpath='{.items[].spec.clusterID}{"\n"}'`
- `oc adm must-gather` is the recommended starting point for diagnostic data when opening a support case
- You need `cluster-admin` privileges and the `oc` CLI installed to properly prepare a support case
- Insights in OpenShift Cluster Manager can proactively identify cluster issues
- Support cases are filed through the Red Hat Customer Portal at `access.redhat.com`, not through the OpenShift console directly (though the console can initiate the process and auto-fill the Cluster ID)

