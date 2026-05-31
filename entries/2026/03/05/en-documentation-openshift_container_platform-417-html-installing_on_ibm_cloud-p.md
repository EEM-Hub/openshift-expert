---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_ibm_cloud/preparing-to-install-on-ibm-cloud
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_ibm_cloud-p.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:48

## Overview
This page describes the supported methods for installing OpenShift Container Platform 4.17 on IBM Cloud. Only installer-provisioned infrastructure (IPI) is supported; user-provisioned infrastructure (UPI) is not available for IBM Cloud at this time.

## Key Concepts
- **Installer-Provisioned Infrastructure (IPI)** is the only supported installation method on IBM Cloud — the installation program provisions the underlying infrastructure automatically.
- **User-Provisioned Infrastructure (UPI)** is **not supported** on IBM Cloud.
- Five distinct installation variants exist, each targeting different network and infrastructure scenarios.

## Commands and Syntax
No specific CLI commands are listed on this page. The installation is driven by the standard OpenShift installation program (`openshift-install`), with variant-specific configuration covered in linked sub-pages.

## Installation Variants

| Variant | Use Case |
|---------|----------|
| **Customized cluster** | Default IPI with installation-time customizations; additional post-install customization available |
| **Network customizations** | Custom network configuration (IP allocations, network requirements) applied during install |
| **Existing VPC** | Install into a pre-existing IBM Cloud VPC (for orgs with account/infrastructure constraints) |
| **Private cluster on existing VPC** | Deploy on an internal network not visible to the internet |
| **Restricted network** | Air-gapped/disconnected install using an internal mirror of release content; no internet required |

## Relationships
- **Architecture → Installation process**: The IPI process is described in the Architecture documentation.
- **Post-installation configuration**: Many customizations are deferred to post-install tasks.
- **Next step**: Configuring an IBM Cloud account is the prerequisite before running any installation method.
- Relates to broader OCP installation topics (IPI vs UPI patterns used on other platforms like AWS, Azure, GCP).

## Exam-Relevant Points
- IBM Cloud supports **only IPI** — UPI is explicitly not supported (likely a trick question target).
- A **private cluster** can be installed on an existing VPC to keep the cluster off the public internet.
- **Restricted network** installs use an internal mirror and do not require internet connectivity.
- Installing into an **existing VPC** is the method for organizations with constraints on creating new infrastructure/accounts.
- Post-installation customization is available beyond what the installer exposes at install time.

