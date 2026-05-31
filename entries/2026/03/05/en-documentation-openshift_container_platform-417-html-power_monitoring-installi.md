---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/power_monitoring/installing-power-monitoring
source: sources/en-documentation-openshift_container_platform-417-html-power_monitoring-installi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:26

## Overview
This page describes how to install and configure power monitoring for Red Hat OpenShift by deploying the Power Monitoring Operator from OperatorHub and creating a PowerMonitor custom resource to deploy Kepler for energy consumption tracking.

## Key Concepts
- **Power monitoring** is a **Technology Preview** feature — not supported under production SLAs, not recommended for production use
- The **Power Monitoring Operator** is installed from OperatorHub and makes power monitoring available across all namespaces
- **Kepler** is the underlying technology deployed by the PowerMonitor custom resource
- The `Kepler` CRD is **deprecated** — replaced by the `PowerMonitor` CRD
- The PowerMonitor instance **must** be named `power-monitor` — all other instance names are ignored by the operator
- Any previously installed versions of the Power Monitoring Operator must be **removed before installation**

## Commands and Syntax
No CLI commands; installation is performed via the web console:

1. **Install Operator**: Operators → OperatorHub → search "power monitoring" → Install
2. **Deploy PowerMonitor CR**: Operators → Installed Operators → Power monitoring for Red Hat OpenShift → PowerMonitor tab → Create PowerMonitor (name: `power-monitor`)
3. **Verify**: Operators → Installed Operators → Status should show "Succeeded"

## Relationships
- **OperatorHub / OLM**: Power Monitoring Operator is installed through the standard Operator Lifecycle Manager workflow
- **Kepler**: The actual power measurement component deployed by the PowerMonitor CR
- **Monitoring / Dashboards**: Creating the PowerMonitor CR also deploys power monitoring dashboards (ties into OpenShift monitoring stack)
- **Technology Preview process**: Falls under Red Hat's Technology Preview support scope

## Exam-Relevant Points
- Power monitoring is **Technology Preview only** — know what that means for support scope
- Requires **cluster-admin** role to install
- The PowerMonitor CR name **must be exactly `power-monitor`** — a common gotcha
- The `Kepler` CRD is deprecated in favor of `PowerMonitor`
- Previous versions of the operator must be removed before installing a new one
- Installation makes power monitoring available in **all namespaces**

