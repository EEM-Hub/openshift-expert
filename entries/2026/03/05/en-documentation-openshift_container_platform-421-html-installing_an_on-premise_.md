---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_an_on-premise_cluster_with_the_agent-based_installer
source: sources/en-documentation-openshift_container_platform-421-html-installing_an_on-premise_.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:42

## Overview
This page serves as the landing page for documentation on installing an on-premise OpenShift Container Platform cluster using the Agent-based Installer. It covers OCP 4.21 and describes the process of deploying clusters to on-premise infrastructure using the agent-based installation method.

## Key Concepts
- **Agent-based Installer**: A deployment method for installing OpenShift Container Platform clusters on on-premise (non-cloud) infrastructure
- Targets **OCP 4.21** (also available across many prior versions back to 3.x)
- Designed specifically for **on-premise** environments (bare metal, vSphere, etc.), as distinct from cloud-based or assisted installations
- The Agent-based Installer is a self-contained installation approach that does not require a separate bootstrap node or external services like the Assisted Installer SaaS

## Commands and Syntax
No specific commands or configuration syntax were included in this landing page excerpt. The full document (available in multi-page, single-page, or PDF format) would contain the detailed procedures.

## Relationships
- **Installation methods**: The Agent-based Installer is one of several OCP installation methods alongside IPI (Installer-Provisioned Infrastructure), UPI (User-Provisioned Infrastructure), and the Assisted Installer
- **On-premise platforms**: Relates to bare metal, vSphere, and other on-premise platform documentation
- **Agent-based workflow**: Connects to `agent-config.yaml` and `install-config.yaml` configuration, ISO generation, and cluster bootstrapping topics

## Exam-Relevant Points
- The Agent-based Installer is the recommended method for **disconnected/air-gapped on-premise installations**
- It is distinct from other installation methods (IPI, UPI, Assisted Installer) — know when to choose each
- Agent-based installation generates a bootable ISO that contains the cluster configuration, eliminating the need for a separate bootstrap machine
- This method is available starting from OCP 4.12+

---

*Note: The source document provided was the landing/index page only. The full document would contain detailed installation procedures, prerequisites, and configuration examples.*

