---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_azure
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_azure.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:44

## Overview
This is the landing page for installing OpenShift Container Platform 4.21 on Microsoft Azure. It serves as the top-level entry point for all Azure installation methods and procedures. The page itself contains minimal content beyond navigation; the substantive documentation lives in its child pages covering specific installation approaches (IPI, UPI, customizations, networking, etc.).

## Key Concepts
- OpenShift Container Platform supports Azure as a first-class cloud provider installation target
- Documentation applies to OCP version 4.21 (with versions available back to 3.0)
- Azure installation is one of several supported cloud provider installation paths (alongside AWS, GCP, etc.)

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Child pages contain the actual installation procedures.

## Relationships
- **Parent topic**: OpenShift Container Platform installation (platform-agnostic concepts)
- **Sibling topics**: Installing on AWS, Installing on GCP, Installing on bare metal, Installing on vSphere, and other platform-specific installation guides
- **Child topics** (expected): Installer-provisioned infrastructure (IPI) on Azure, user-provisioned infrastructure (UPI) on Azure, Azure networking requirements, Azure IAM/credential configuration, Azure Stack Hub installation
- **Related**: Azure cloud provider configuration, Azure storage (CSI), Azure load balancers, machine sets on Azure

## Exam-Relevant Points
- Azure is an officially supported installation target for OpenShift Container Platform
- Know that OCP installation docs are versioned — the correct version must match your cluster version
- Understand the distinction between this landing page structure and the specific installation methods (IPI vs UPI) that would be detailed in sub-pages

