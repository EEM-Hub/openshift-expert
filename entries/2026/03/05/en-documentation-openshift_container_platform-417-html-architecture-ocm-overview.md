---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/architecture/ocm-overview-ocp
source: sources/en-documentation-openshift_container_platform-417-html-architecture-ocm-overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:23

## Overview
Red Hat OpenShift Cluster Manager (OCM) is a managed service providing a single dashboard to install, modify, operate, and upgrade OpenShift clusters. It supports OpenShift Container Platform (self-managed), Red Hat OpenShift Service on AWS (ROSA), and OpenShift Dedicated clusters, offering lifecycle management from installation through ongoing operations.

## Key Concepts
- **OpenShift Cluster Manager (OCM)** — centralized web-based management console for all OpenShift clusters in an organization
- Accessible at `console.redhat.com/openshift` with a Red Hat account that belongs to an OpenShift organization
- Supports three cluster types: OCP (self-installed), ROSA, and OpenShift Dedicated
- **Cluster ID** — unique identifier used for CLI commands against the cluster
- **Domain prefix** — defaults to the cluster name, used throughout the cluster
- **Delete Protection** — can be enabled/disabled per cluster to prevent accidental deletion
- **Insights Advisor** — leverages Remote Health functionality to identify risks to security, performance, availability, and stability
- **Machine pools** — groupings of compute nodes that can be created/edited if quota is available
- **Update strategy** — can be automatic (scheduled day/time) or manual

## Commands and Syntax
No CLI commands are described on this page. All interactions are through the web UI at:
```
https://console.redhat.com/openshift
```

## Relationships
- **Insights Advisor** connects to the Remote Health / Telemetry subsystem of OCP
- **Access control tab** relates to identity providers and RBAC — cluster owners can grant "Cluster Editor" roles
- **Machine pools** relate to cluster scaling, node labels, taints, and AWS security groups
- **OIDC configuration** ties into authentication and identity management
- **Networking tab** relates to cluster network configuration (address/prefix)
- OCM is the management layer above the individual cluster — it does not replace the in-cluster web console but complements it (the "Open console" action launches the cluster's own web console)

## Exam-Relevant Points
- OCM URL: `console.redhat.com/openshift`
- Prerequisites: Red Hat account in an OpenShift organization; organization must have specified quota for cluster creation
- Key cluster tabs: Overview, Access control, Add-ons, Networking, Insights Advisor, Machine pools, Support, Settings
- The **Cluster ID** is used when issuing CLI commands to the cluster
- Update strategy options: automatic (specific day/time) or manual
- Cluster owners can grant the **Cluster Editor** role to other users via the Access control tab
- Notification contacts for cluster alerts are configured in the **Support** tab
- Machine pool editing allows changing node count per availability zone, node labels, and taints
- The **Control plane type** field only appears for clusters using hosted control plane architecture
- Availability zones can be **single** or **multizone**

