---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_nutanix
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_nutanix.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:52

## Overview
This is the landing page for installing OpenShift Container Platform 4.17 on Nutanix infrastructure. It serves as the top-level index for Nutanix installation documentation, covering the methods and procedures for deploying OCP clusters on the Nutanix hyperconverged infrastructure (HCI) platform.

## Key Concepts
- **Nutanix as an installation target**: OpenShift Container Platform supports Nutanix as a first-class installation platform (added as a supported platform starting in OCP 4.11).
- **Nutanix AHV**: The Nutanix Acropolis Hypervisor (AHV) is the virtualization layer on which OCP nodes run.
- **Prism Central**: Nutanix management plane that OCP integrates with for infrastructure provisioning and lifecycle management.
- **IPI (Installer-Provisioned Infrastructure)**: Nutanix supports IPI installations where the installer automates VM creation and infrastructure setup.
- **Platform integration**: OCP on Nutanix includes CSI storage integration (Nutanix Volumes/Files) and cloud-provider functionality.

## Commands and Syntax
The source page is an index page and does not contain specific commands. Sub-pages would cover:
- `openshift-install create install-config` — generating the install config targeting Nutanix
- `openshift-install create cluster` — deploying the cluster
- `install-config.yaml` platform section with `nutanix` stanza (Prism Central endpoint, subnet, credentials)

## Relationships
- **Installation methods**: Relates to IPI and potentially assisted-installer workflows.
- **Platform prerequisites**: Requires Nutanix Prism Central API access, AHV cluster, IPAM or DHCP networking, and DNS configuration.
- **Storage**: Connects to Nutanix CSI driver configuration for persistent volumes.
- **Post-installation**: Links to cluster customization, day-2 operations, and Nutanix-specific Machine API resources.
- **Version compatibility**: Part of the OCP 4.17 documentation set; Nutanix support introduced in 4.11.

## Exam-Relevant Points
- Nutanix is a **supported IPI platform** for OpenShift Container Platform (from 4.11 onward).
- OCP on Nutanix runs on the **AHV hypervisor** and integrates with **Prism Central** (not Prism Element directly for IPI).
- The installation requires configuring the `nutanix` platform section in `install-config.yaml` with Prism Central endpoint, credentials, and subnet details.
- Nutanix provides **CSI-based persistent storage** integration out of the box.
- This is a landing page only — the substantive installation procedures are in the sub-pages.

