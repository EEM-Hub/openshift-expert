---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/support-overview
source: sources/en-documentation-openshift_container_platform-417-html-support-support-overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:06

## Overview
The OpenShift Container Platform Support Overview describes the tools and processes available to cluster administrators for gathering cluster data, monitoring cluster health, and troubleshooting issues. It covers remote health monitoring (Telemetry and Insights Operator), data gathering tools (must-gather, sosreport), and troubleshooting procedures for various cluster components.

## Key Concepts
- **Remote Health Monitoring**: OCP automatically collects telemetry and configuration data and reports it to Red Hat via two mechanisms
- **Telemetry Client**: Gathers and uploads metrics to Red Hat **every 4 minutes and 30 seconds**; used to monitor clusters, roll out upgrades, and improve upgrade experience
- **Insights Operator**: Installed and enabled **by default**; reports configuration and component failure status **every 2 hours**; proactively identifies potential cluster issues and provides solutions in OpenShift Cluster Manager
- **Connected vs. Restricted Networks**: Remote health monitoring works in both; restricted networks have a separate workflow
- **must-gather**: Primary tool for collecting cluster debugging information when opening a support case
- **sosreport**: Collects configuration details, system information, and diagnostic data
- **Cluster ID**: Unique identifier required when submitting support cases
- **Multi-attach storage error**: Occurs when a failed node cannot unmount an attached volume, blocking the new node from mounting it

## Commands and Syntax
- `must-gather` — collect cluster information for support cases
- `sosreport` — collect system-level diagnostic data
- `bootkube.service` journald logs — gathered from bootstrap node for bootstrap issues
- `journald` unit logs and `/var/log` — gathered from cluster nodes for node issues
- Increase `oc` log level to diagnose CLI issues
- Configure Open vSwitch log level (temporarily or permanently) for network troubleshooting

## Relationships
- **Insights Operator** → OpenShift Cluster Manager (displays recommendations)
- **CRI-O** — container runtime on every node; troubleshoot via journald logs
- **RHCOS (Red Hat Enterprise Linux CoreOS)** — underlying OS; kernel crashes investigated via kdump
- **Open vSwitch** — network layer; log level adjustments for network troubleshooting
- **Operators** — check subscription status, pod health, and logs
- **S2I (Source-to-Image)** — build process troubleshooting via diagnostic data
- **Storage** — RWX volumes enable multi-attach; RWO volumes require node recovery or deletion

## Exam-Relevant Points
- Telemetry uploads every **4 minutes 30 seconds**; Insights Operator reports every **2 hours**
- Insights Operator is **enabled by default** and can be optionally disabled
- **must-gather** is the recommended tool when opening a support case with Red Hat
- Multi-attach storage errors are resolved by either using **RWX volumes** or recovering/deleting the failed node (for RWO)
- CRI-O is the container runtime engine on OCP cluster nodes
- OCP runs on **Red Hat Enterprise Linux CoreOS (RHCOS)**
- Use **kdump** for kernel crash analysis on RHCOS
- The `oc` CLI can increase log level for debugging
- Bootstrap troubleshooting uses `bootkube.service` journald logs

