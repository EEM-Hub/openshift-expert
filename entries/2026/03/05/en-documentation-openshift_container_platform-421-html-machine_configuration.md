---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/machine_configuration
source: sources/en-documentation-openshift_container_platform-421-html-machine_configuration.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:48

## Overview
The Machine Configuration topic covers how to manage and apply configuration changes to the base operating system and container runtimes on OpenShift Container Platform nodes. This includes modifying systemd, CRI-O, Kubelet, the kernel, and other system features using MachineConfig, KubeletConfig, and ContainerRuntimeConfig custom resources, as well as using image layering to customize node operating systems.

## Key Concepts
- **MachineConfig** — Custom resource for declaring desired OS-level and runtime configuration for nodes (systemd units, files, kernel arguments, etc.)
- **KubeletConfig** — Custom resource for managing Kubelet configuration on nodes
- **ContainerRuntimeConfig** — Custom resource for managing CRI-O container runtime settings
- **Image layering** — Mechanism to customize the underlying node OS by layering additional container images onto the base RHCOS image of worker (or other) nodes
- The scope covers: systemd, CRI-O, Kubelet, kernel parameters, and other system-level features
- Configuration is applied declaratively through these CR objects and managed by the Machine Config Operator (MCO)

## Commands and Syntax
- No specific commands included on this index page; the detailed commands and configuration syntax are in the sub-pages covering MachineConfig, KubeletConfig, ContainerRuntimeConfig, and image layering workflows.

## Relationships
- **Machine Config Operator (MCO)** — The operator that reconciles MachineConfig objects and applies them to nodes
- **MachineConfigPool** — Groups nodes that share the same machine configuration (e.g., worker, master pools)
- **RHCOS (Red Hat Enterprise Linux CoreOS)** — The immutable base OS that MachineConfig modifies
- **CRI-O** — The container runtime configured via ContainerRuntimeConfig
- **Kubelet** — The node agent configured via KubeletConfig
- **Image layering** connects to custom OS extensions and node customization workflows

## Exam-Relevant Points
- Three distinct CR types control node configuration: **MachineConfig** (OS-level), **KubeletConfig** (kubelet), **ContainerRuntimeConfig** (CRI-O)
- Image layering is the supported method for adding custom content to node OS images without building entirely custom images
- MachineConfig manages systemd units, files, kernel arguments, and other OS-level settings declaratively
- Changes applied via MachineConfig trigger node reboots (rolled out by the MCO through MachineConfigPools)
- Know which CR to use for which component: kubelet settings → KubeletConfig, CRI-O settings → ContainerRuntimeConfig, everything else OS-level → MachineConfig

