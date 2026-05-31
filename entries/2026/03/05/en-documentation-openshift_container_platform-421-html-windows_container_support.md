---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/windows_container_support_for_openshift
source: sources/en-documentation-openshift_container_platform-421-html-windows_container_support.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:02

## Overview
Windows Container Support for OpenShift (also called "Red Hat OpenShift for Windows Containers") provides built-in support for running Microsoft Windows Server containers on OpenShift Container Platform. This is a landing page for the full guide, available from OCP 4.21 documentation.

## Key Concepts
- OpenShift Container Platform natively supports running **Microsoft Windows Server containers** alongside Linux containers
- This capability is referred to as **Red Hat OpenShift for Windows Containers** (WMCO-managed)
- Available in OCP 4.21 (and various prior versions back to 3.x, though Windows support matured in 4.x)
- Windows containers run on **Windows worker nodes** that are added to an otherwise Linux-based cluster

## Commands and Syntax
No commands or configuration syntax provided on this landing page — the detailed guide covers:
- Windows Machine Config Operator (WMCO) installation and configuration
- Adding Windows worker nodes
- Scheduling Windows workloads

## Relationships
- **Windows Machine Config Operator (WMCO)**: The operator that manages Windows node lifecycle
- **Machine API / MachineSets**: Used to provision Windows nodes in cloud environments
- **Node management**: Windows nodes join the cluster as worker nodes with Windows-specific taints/tolerations
- **Networking**: Windows containers integrate with the cluster's OVN-Kubernetes network plugin (hybrid networking)
- **Container runtime**: Windows nodes use the Windows container runtime rather than CRI-O

## Exam-Relevant Points
- OpenShift supports **Windows Server containers** natively via the Windows Machine Config Operator
- Windows container support is a **built-in** capability of OpenShift Container Platform (not a third-party add-on)
- This feature is called **Red Hat OpenShift for Windows Containers**
- Windows nodes function as **worker nodes only** — control plane nodes must be Linux
- OVN-Kubernetes with **hybrid networking** is required for Windows container support

