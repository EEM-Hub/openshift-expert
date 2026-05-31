---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/using-dashboard-to-get-cluster-info
source: sources/en-documentation-openshift_container_platform-417-html-web_console-using-dashboa.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:26

## Overview
The OpenShift Container Platform web console provides a dashboard (accessed via **Home > Overview**) that displays high-level cluster information through a series of dashboard cards. This page also covers how resource limits and quotas are visually indicated in the Developer perspective's Topology view.

## Key Concepts
- The OCP dashboard is organized into **dashboard cards**, each focusing on a specific aspect of cluster health and status.
- **Details card**: Shows cluster ID, provider, version, and overall status (ok, error, warning, in progress, unknown). Resources can define custom status names.
- **Cluster Inventory card**: Counts of key resources (nodes, pods, PVCs, bare metal hosts) with associated statuses. Bare metal hosts only appear in **metal3** environments.
- **Status card**: Shows how cluster resources (CPU, memory, storage) are consumed. Clicking a resource navigates to a detailed page listing top-consuming pods and nodes.
- **Cluster Utilization card**: Capacity trends over time for CPU, memory, storage, network, and pod count — helps identify patterns of high resource consumption.
- **Activity card**: Recent cluster events such as pod creation or VM migration.
- **Resource limits/quotas visualization**: In the Developer perspective's **Topology view**, a yellow border around a resource name indicates resource limitations or quota messages. When zoomed out, a yellow dot appears instead.
- In **List View**, an **Alerts** column indicates if a resource limit/quota message is available.

## Commands and Syntax
- No CLI commands on this page — this is purely web console navigation:
  - Dashboard: **Home > Overview**
  - Resource limits: **Developer perspective > Topology view**
  - List View: accessible via **View Shortcuts** menu in Developer perspective

## Relationships
- **Monitoring and Observability**: The dashboard cards relate to cluster monitoring, metrics, and alerting features.
- **Resource Quotas and Limit Ranges**: The quota/limit indicators in Topology view connect to Kubernetes ResourceQuota and LimitRange objects.
- **Web Console perspectives**: Dashboard is in the **Administrator** perspective; quota indicators appear in the **Developer** perspective.
- **Bare Metal (metal3)**: Cluster Inventory's bare metal host listing ties to the bare metal provisioning and IPI installer topics.
- **Virtualization**: Activity card mentions VM migration, linking to OpenShift Virtualization.

## Exam-Relevant Points
- The dashboard is accessed at **Home > Overview** in the web console.
- Five dashboard cards: Details, Cluster Inventory, Status, Cluster Utilization, Activity.
- Valid status values: **ok, error, warning, in progress, unknown** (plus custom statuses).
- Bare metal hosts in Cluster Inventory are **only visible in metal3 environments**.
- Yellow border in Topology view = resource limit or quota reached; yellow dot when zoomed out.
- The Status card lets you drill down to see which **pods and nodes** consume the most CPU, memory, or storage.
- Cluster Utilization tracks five metrics: CPU time, memory, storage, network, pod count.

