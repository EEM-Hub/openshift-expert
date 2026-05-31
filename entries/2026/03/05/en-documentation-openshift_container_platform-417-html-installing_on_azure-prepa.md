---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_azure/preparing-to-install-on-azure
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_azure-prepa.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:46

## Overview
This page describes the various methods for installing OpenShift Container Platform 4.17 on Microsoft Azure, divided into two main categories: installer-provisioned infrastructure (IPI) and user-provisioned infrastructure (UPI). IPI is the default method where the installation program handles infrastructure provisioning, while UPI requires the administrator to manage cluster resources manually.

## Key Concepts
- **Installer-Provisioned Infrastructure (IPI)**: The OpenShift installation program provisions and manages the underlying Azure infrastructure automatically. This is the default installation type.
- **User-Provisioned Infrastructure (UPI)**: The administrator provisions and maintains the Azure infrastructure themselves, giving more control but more responsibility.
- **Azure Resource Manager (ARM) templates**: Provided templates that assist with UPI installations on Azure.
- **Private cluster**: A cluster deployed into an existing VNet that is not visible to the internet.
- **Restricted network install**: An installation that does not require active internet access; uses an internal mirror of release content on an existing Azure VNet.
- **Microsoft Azure Government (MAG)**: Specialized Azure regions for US government workloads, supported by OpenShift.

## Commands and Syntax
No specific CLI commands on this page — it is an index of installation methods. The next step referenced is **Configuring an Azure account**, which precedes any installation.

## Relationships
- **Architecture**: Links to the installation process overview in the Architecture documentation.
- **Post-installation configuration**: Many customizations are available after install, not just during.
- **Azure account configuration**: Required prerequisite before any Azure installation method.
- **Networking**: Network customization is a distinct installation variant (custom IP allocations, existing VNet reuse).
- **Restricted/disconnected environments**: Both IPI and UPI support restricted network installations on Azure.

## Exam-Relevant Points
- **IPI is the default** installation method; UPI requires self-managed infrastructure.
- There are **7 IPI methods** and **2 UPI methods** for Azure.
- Installing into an **existing VNet** is supported for both private clusters and environments with organizational constraints.
- **Restricted network installs** require an internal mirror of installation content and work with both IPI and UPI.
- **ARM templates** are the mechanism for UPI installations on Azure.
- **Azure Government regions** are explicitly supported for sensitive/government workloads.
- Post-installation customization is separate from install-time customization — not everything must be configured at install time.

