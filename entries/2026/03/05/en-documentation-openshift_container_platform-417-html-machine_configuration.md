---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_configuration
source: sources/en-documentation-openshift_container_platform-417-html-machine_configuration.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:06

## Overview
The Machine Configuration topic covers how OpenShift Container Platform manages and applies configuration changes to the base operating system and container runtimes on cluster nodes. This is done through custom resources like MachineConfig, KubeletConfig, and ContainerRuntimeConfig, as well as image layering for node OS customization.

## Key Concepts
- **MachineConfig**: Object used to manage low-level node configuration — systemd units, files, kernel arguments, and other OS-level settings.
- **KubeletConfig**: Object for managing Kubelet configuration on nodes.
- **ContainerRuntimeConfig**: Object for managing CRI-O container runtime configuration.
- **Image Layering**: Feature that allows customizing the underlying node operating system by layering additional images onto the base RHCOS image for worker nodes.
- **Scope of managed components**: systemd, CRI-O, Kubelet, kernel, and other system-level features.
- The base operating system for OCP nodes is RHCOS (Red Hat Enterprise Linux CoreOS), which is managed declaratively through these machine config mechanisms rather than by logging into nodes directly.

## Commands and Syntax
_(This landing page does not include specific commands; detailed commands are in sub-pages covering MachineConfig object creation, `oc` commands for applying configs, and image layering procedures.)_

Typical patterns include:
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: example-config
spec:
  config:
    # Ignition-format configuration
```

## Relationships
- **Machine Config Operator (MCO)**: The operator that watches MachineConfig objects and applies them to nodes; central to this topic.
- **Machine Config Pools (MCP)**: Groups of nodes (e.g., `worker`, `master`) that receive specific sets of MachineConfigs.
- **Node management**: Directly relates to how nodes are provisioned, updated, and maintained.
- **Cluster updates**: MachineConfig changes can trigger node reboots and rolling updates across pools.
- **RHCOS**: The immutable node OS that MachineConfig manages declaratively.
- **CRI-O / Kubelet**: Container runtime and node agent whose configurations are managed through dedicated CR types.

## Exam-Relevant Points
- Know the three configuration objects: **MachineConfig**, **KubeletConfig**, and **ContainerRuntimeConfig** — and what each manages.
- MachineConfig handles OS-level changes: systemd units, files on disk, kernel arguments, kernel modules.
- KubeletConfig is specifically for Kubelet parameters (e.g., pod limits, eviction thresholds).
- ContainerRuntimeConfig is specifically for CRI-O settings (e.g., pids_limit, log_size_max).
- **Image layering** is a newer feature for customizing node OS without traditional MachineConfig file injection — important to understand when to use each approach.
- Changes applied via MachineConfig typically cause **node reboots** as the MCO rolls updates through each pool.
- Configs are applied per **MachineConfigPool** using label selectors (role labels like `worker` or `master`).

