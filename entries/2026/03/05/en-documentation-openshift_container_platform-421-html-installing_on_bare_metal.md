---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_bare_metal
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_bare_metal.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:44

## Overview
This is the landing page for installing OpenShift Container Platform 4.21 on bare metal infrastructure. It serves as an index to the various bare metal installation methods and procedures. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- OpenShift Container Platform supports **bare metal** as a first-class installation target
- Bare metal installation means deploying OCP directly on physical servers without an underlying virtualization or cloud layer
- OCP 4.21 is the version documented here
- Multiple installation methods exist for bare metal (IPI, UPI, agent-based, etc. — referenced from sub-pages)

## Commands and Syntax
No commands or configuration syntax are present on this landing page. Specific installation procedures are covered in the child pages.

## Relationships
- **Parent topic**: Installing OpenShift Container Platform (general installation)
- **Sibling topics**: Installing on AWS, Azure, GCP, vSphere, and other platforms
- **Child topics** (typical for this section): Prerequisites, installer-provisioned infrastructure (IPI) on bare metal, user-provisioned infrastructure (UPI) on bare metal, agent-based installation, network configuration, storage considerations
- **Related**: Bare metal is also relevant to the **Assisted Installer** and **Agent-based installer** workflows

## Exam-Relevant Points
- Bare metal is a supported installation platform for OCP 4.x
- Know the distinction between **IPI** (installer-provisioned) and **UPI** (user-provisioned) bare metal installations
- Bare metal IPI uses the **Baseboard Management Controller (BMC)** protocols (IPMI, Redfish) to manage host provisioning
- OCP documentation is version-specific — this covers 4.21

