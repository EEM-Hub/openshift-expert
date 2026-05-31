---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_nutanix
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_nutanix.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:45

## Overview
This is the landing page for installing OpenShift Container Platform (4.21) on Nutanix infrastructure. It serves as an index to the detailed installation guides for deploying OCP clusters on the Nutanix hyperconverged infrastructure platform. The page itself contains minimal content beyond the abstract.

## Key Concepts
- **Nutanix** is a supported installation target for OpenShift Container Platform
- OCP 4.21 is the documented version for this installation path
- Nutanix is categorized as a distinct installation platform alongside others (AWS, Azure, vSphere, bare metal, etc.)

## Commands and Syntax
No specific commands or configuration syntax are provided on this index page. The actual installation procedures would be found in the sub-pages covering:
- Installer-provisioned infrastructure (IPI) on Nutanix
- Customizing the installation
- Prerequisites and platform-specific configuration

## Relationships
- **Installation methods**: Nutanix installation fits into OCP's broader set of supported platforms
- **Nutanix CSI**: Nutanix installations typically use the Nutanix CSI driver for persistent storage
- **Platform integration**: Nutanix Prism Central is used as the management plane for OCP cluster provisioning
- **Infrastructure**: Nutanix AHV is the hypervisor layer; Prism Element manages individual clusters

## Exam-Relevant Points
- Nutanix is a **supported installation platform** for OpenShift Container Platform
- Know that Nutanix is listed among the platform-specific installation options (not just bare-metal or generic)
- OCP on Nutanix uses installer-provisioned infrastructure (IPI) as the primary installation method
- Nutanix AOS and Prism Central versions must meet compatibility requirements for OCP installation

