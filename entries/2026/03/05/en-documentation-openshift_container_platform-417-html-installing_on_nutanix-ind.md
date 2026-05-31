---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_nutanix/index
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_nutanix-ind.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:50

## Overview
This is the landing page for installing OpenShift Container Platform 4.17 on Nutanix infrastructure. It serves as an index to the detailed installation guides for deploying OCP clusters on Nutanix AHV (Acropolis Hypervisor) environments. The page itself contains no procedural content — it links to sub-pages covering specific installation methods.

## Key Concepts
- **Nutanix** is a supported installation platform for OpenShift Container Platform starting from OCP 4.x
- Nutanix installations run on **Nutanix AHV** (the native Nutanix hypervisor)
- OCP on Nutanix supports both **IPI (Installer-Provisioned Infrastructure)** and **UPI (User-Provisioned Infrastructure)** installation methods
- The Nutanix platform integrates with the OpenShift installer via the **Nutanix Prism Central API**
- Nutanix is classified as a **platform provider** (not bare metal, not cloud), giving it platform-aware features like dynamic storage provisioning and machine management

## Commands and Syntax
No commands are present on this landing page. Sub-pages would cover:
- `openshift-install create install-config` with `platform.nutanix` configuration
- `openshift-install create cluster` for IPI deployments
- Nutanix-specific `install-config.yaml` fields (Prism Central endpoint, subnet UUIDs, storage containers)

## Relationships
- **Installer-Provisioned Infrastructure (IPI)**: Nutanix supports full IPI where the installer manages VM lifecycle via Prism Central
- **Machine API / CSI**: Nutanix platform integration provides a Machine API provider and CSI driver for persistent storage
- **Platform prerequisites**: Requires Nutanix AOS, Prism Central, and AHV at supported versions
- **Networking**: Connects to OCP networking topics (OVN-Kubernetes, load balancer requirements)
- **Post-installation**: Relates to Nutanix CSI Operator for storage, and cluster scaling via MachineSets

## Exam-Relevant Points
- Nutanix is a **supported installation platform** for OCP 4.17
- Nutanix installations use **Prism Central** (not Prism Element) as the API endpoint
- The Nutanix platform type enables **integrated machine management** and **dynamic storage provisioning**
- Know that Nutanix is distinct from vSphere — it uses AHV, not ESXi
- Landing page confirms availability across OCP versions 4.x (version matrix awareness)

