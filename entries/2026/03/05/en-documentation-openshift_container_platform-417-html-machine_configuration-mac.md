---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_configuration/machine-config-daemon-metrics
source: sources/en-documentation-openshift_container_platform-417-html-machine_configuration-mac.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:05

## Overview
The Machine Config Daemon (MCD) runs on every node in an OpenShift cluster as part of the Machine Config Operator. It manages configuration changes and updates on each node and exposes metrics accessible via the Prometheus Cluster Monitoring stack (available since OCP 4.3).

## Key Concepts
- MCD runs as a DaemonSet — one instance per node in the cluster
- MCD metrics are consumed through the built-in Prometheus monitoring stack
- Metrics marked with `*` indicate serious errors that can block updates and upgrades
- MCD states: **Done**, **Working**, **Degraded** (with reason)
- The most comprehensive log collection method is `oc adm must-gather`

## Commands and Syntax
```bash
# View MCD container logs for a specific node's daemon pod
oc logs -f -n openshift-machine-config-operator machine-config-daemon-<hash> -c machine-config-daemon

# Debug a node to check kubelet health logs
oc debug node/<node> -- chroot /host journalctl -u kubelet

# Gather comprehensive cluster diagnostics
oc adm must-gather
```

## Key Metrics

| Metric | What It Shows | Critical? |
|--------|--------------|-----------|
| `mcd_host_os_and_version` | OS type (RHCOS/RHEL) and version | No |
| `mcd_drain_err` | Failed drain errors | Yes* |
| `mcd_pivot_err` | OS pivot/upgrade errors | Yes* |
| `mcd_state` | Node MCD state (Done/Working/Degraded) | No |
| `mcd_kubelet_state` | Kubelet health failures (threshold: >2) | Yes* |
| `mcd_reboot_err` | Failed reboot errors | Yes* |
| `mcd_update_state` | Config update success/failure | No |

## Relationships
- **Machine Config Operator (MCO)** — MCD is a component of the MCO
- **Prometheus/Cluster Monitoring** — MCD metrics are scraped and viewable through the monitoring stack
- **Kubelet** — MCD monitors kubelet health; failures surface via `mcd_kubelet_state`
- **Node drains and reboots** — MCD orchestrates drains and reboots during config updates; errors here block rolling updates
- **Rendered machine configs** — `mcd_update_state` tracks application of `rendered-master/rendered-worker-XXXX` configs

## Exam-Relevant Points
- Four critical (`*`) metrics that can block updates: `mcd_drain_err`, `mcd_pivot_err`, `mcd_kubelet_state`, `mcd_reboot_err`
- MCD has exactly three states: **Done**, **Working**, **Degraded**
- Kubelet health failure threshold is **2** — exceeding it signals a problem
- MCD logs are in namespace `openshift-machine-config-operator`, container `machine-config-daemon`
- Drain failures may need multiple retries; terminal failures block updates
- `mcd_update_state` expected value format: `rendered-master-XXXX` or `rendered-worker-XXXX`
- MCD metrics available since OCP **4.3**

