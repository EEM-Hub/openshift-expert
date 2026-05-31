---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_azure_stack_hub
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_azure_stack.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:44

## Overview
This is the landing page for installing OpenShift Container Platform 4.21 on Azure Stack Hub. Azure Stack Hub is Microsoft's hybrid cloud platform that lets organizations run Azure services in their own datacenter. The page serves as an entry point to the full installation guide but contains minimal technical content itself — it is primarily a navigational wrapper.

## Key Concepts
- **Azure Stack Hub** is a distinct deployment target from standard Azure — it is an on-premises extension of Azure with a subset of Azure services.
- OpenShift Container Platform supports Azure Stack Hub as a first-class installation platform (separate from regular Azure).
- The documentation applies to OCP **4.21** specifically, with version-specific docs available from 3.0 through 4.21.

## Commands and Syntax
No commands or configuration syntax are present on this landing page. The actual installation procedures are in the sub-pages linked from this entry point.

## Relationships
- **Azure vs. Azure Stack Hub**: These are separate installation targets with distinct documentation paths. Azure Stack Hub has different API endpoints, available VM sizes, and networking constraints compared to public Azure.
- **Installer-Provisioned Infrastructure (IPI)**: Azure Stack Hub installations typically use IPI, where the installer provisions infrastructure automatically.
- **Prerequisites**: Connects to Azure Stack Hub subscription setup, service principal creation, DNS configuration, and network requirements.

## Exam-Relevant Points
- Azure Stack Hub is a **supported installation platform** for OpenShift Container Platform — know that it is distinct from standard Azure.
- Installation documentation is **version-specific** — the correct version docs must be consulted.
- Azure Stack Hub is classified under the broader category of **cloud provider installations**, alongside AWS, GCP, and standard Azure.

