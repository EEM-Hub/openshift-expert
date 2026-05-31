---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_configuration/index
source: sources/en-documentation-openshift_container_platform-417-html-machine_configuration-ind.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:05

## Overview
The Machine Configuration topic in OpenShift Container Platform 4.17 covers how to manage and apply configuration changes to the base operating system and container runtimes on cluster nodes. This includes modifying systemd units, CRI-O, Kubelet, the kernel, and other system features using MachineConfig, KubeletConfig, and ContainerRuntimeConfig custom resources, as well as using image layering to customize node operating systems.

## Key Concepts
- **MachineConfig** — CR used to apply low-level configuration changes to RHCOS nodes (systemd units, files, kernel arguments, etc.)
- **KubeletConfig** — CR for managing Kubelet configuration on nodes
- **ContainerRuntimeConfig** — CR for managing CRI-O container runtime settings
- **Image layering** — Mechanism to customize the underlying node OS by layering additional container images onto the base RHCOS image for worker nodes
- The Machine Config Operator (MCO) is the controller responsible for reconciling these resources and applying changes to nodes
- Configuration targets include: systemd, CRI-O, Kubelet, kernel parameters, and other OS-level features

## Commands and Syntax
This is a landing/index page — specific commands and syntax are in the sub-pages. The key CRs referenced:
- `MachineConfig` — for OS-level changes
- `KubeletConfig` — for kubelet tuning
- `ContainerRuntimeConfig` — for CRI-O tuning

## Relationships
- **Machine Config Operator (MCO)** — the operator that manages and applies MachineConfig resources
- **MachineConfigPool** — groups nodes that share the same machine configuration (e.g., `worker`, `master`)
- **RHCOS (Red Hat Enterprise Linux CoreOS)** — the immutable OS that MachineConfig modifies
- **Node management** — machine configuration is a key part of how OCP manages node state
- **Cluster upgrades** — MCO plays a role in applying OS-level updates during cluster upgrades
- **Image layering** connects to custom OS extensions and node customization workflows

## Exam-Relevant Points
- MachineConfig, KubeletConfig, and ContainerRuntimeConfig are the three primary CRs for node-level configuration
- MachineConfig targets OS-level settings: systemd units, files on disk, kernel arguments
- KubeletConfig is specifically for Kubelet parameters (separate from MachineConfig)
- ContainerRuntimeConfig is specifically for CRI-O settings (separate from MachineConfig)
- Image layering allows customizing worker node OS images without building entirely custom RHCOS images
- The MCO is the operator responsible for rendering and applying machine configurations to nodes
- Changes applied via MachineConfig typically trigger a rolling node reboot across the affected MachineConfigPool

