---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/power_monitoring/uninstalling-power-monitoring
source: sources/en-documentation-openshift_container_platform-417-html-power_monitoring-uninstal.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:27

## Overview
This page describes how to uninstall the Power Monitoring feature from OpenShift Container Platform 4.17. The process involves deleting the Kepler instance, deleting the PowerMonitor custom resource, and then uninstalling the Power Monitoring Operator via the web console. Power monitoring is a Technology Preview feature and is not supported for production use.

## Key Concepts
- **Power monitoring** is a **Technology Preview** feature — not supported under production SLAs, not functionally complete, not recommended for production use
- **Kepler** is the underlying component that performs power monitoring; it is managed via a `Kepler` CRD
- **PowerMonitor** is a newer CRD introduced in power monitoring 0.5 (Tech Preview) that replaces/supplements the `Kepler` CRD
- Uninstallation is a **three-step ordered process**: delete Kepler instance → delete PowerMonitor CR → uninstall the Operator
- The Kepler instance **must** be deleted before uninstalling the Power Monitoring Operator (explicit warning)
- All operations require `cluster-admin` role

## Commands and Syntax
All procedures are performed via the **web console** (no CLI commands documented):

1. **Delete Kepler**: Operators → Installed Operators → Power monitoring for Red Hat OpenShift → Kepler tab → kebab menu → Delete Kepler
2. **Delete PowerMonitor CR**: Operators → Installed Operators → Power monitoring for Red Hat OpenShift → PowerMonitor tab → kebab menu → Delete PowerMonitor
3. **Uninstall Operator**: Operators → Installed Operators → Power monitoring for Red Hat OpenShift → kebab menu → Uninstall Operator

## Relationships
- **OperatorHub / OLM**: The Power Monitoring Operator is installed and uninstalled through the standard Operator Lifecycle Manager workflow
- **CRDs (Kepler, PowerMonitor)**: Custom resources that must be cleaned up before the Operator itself is removed — standard Operator uninstall pattern in OpenShift
- **Technology Preview scope**: Connects to Red Hat's broader support policy for Tech Preview features

## Exam-Relevant Points
- Power monitoring is **Technology Preview only** — know what that implies for support
- Uninstall order matters: **delete CRD instances first, then the Operator** — this is a common pattern across all OpenShift Operators
- Starting with power monitoring **0.5**, the `PowerMonitor` CRD is used; all `Kepler` CRD instances should also be removed
- Requires **cluster-admin** privileges for all uninstall steps
- The uninstall is performed entirely through the **web console** (Operators → Installed Operators)

