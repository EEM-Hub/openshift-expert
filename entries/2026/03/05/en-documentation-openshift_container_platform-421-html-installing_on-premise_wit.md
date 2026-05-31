---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on-premise_with_assisted_installer
source: sources/en-documentation-openshift_container_platform-421-html-installing_on-premise_wit.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:43

## Overview
This is the landing page for installing OpenShift Container Platform 4.21 on-premise using the Assisted Installer. The Assisted Installer is a SaaS-based or self-hosted installation tool that simplifies deploying OCP clusters by providing a guided, wizard-driven workflow with pre-flight validation checks, reducing the complexity compared to traditional IPI or UPI installation methods.

## Key Concepts
- **Assisted Installer**: A simplified installation method for on-premise OpenShift deployments that guides users through cluster configuration, host discovery, validation, and deployment.
- **On-premise installation**: Deploying OCP on bare-metal or virtualized infrastructure in the customer's own data center (as opposed to cloud-based installations).
- **OCP 4.21**: The target version documented; the Assisted Installer has been available across many OCP 4.x versions.
- The Assisted Installer can run as a hosted SaaS service (console.redhat.com) or be self-hosted via the Assisted Installer Operator (for disconnected/restricted environments).

## Commands and Syntax
- The source page is a top-level index; specific commands and procedures would be found in the sub-pages covering host discovery, cluster configuration, and installation steps.

## Relationships
- **Assisted Installer vs. other install methods**: Complements IPI (Installer-Provisioned Infrastructure), UPI (User-Provisioned Infrastructure), and Agent-based installs. The Assisted Installer is positioned as the easiest on-premise path.
- **Bare-metal / vSphere**: Primary on-premise platforms targeted by the Assisted Installer.
- **console.redhat.com**: The hosted version of the Assisted Installer is accessed through Red Hat's Hybrid Cloud Console.
- **Agent-based installer**: A related method that shares the Assisted Installer's discovery ISO approach but runs fully disconnected without needing a service endpoint.

## Exam-Relevant Points
- The Assisted Installer is the **recommended method for on-premise bare-metal installations** due to its simplified workflow and built-in validation.
- It performs **pre-flight host validation** (CPU, memory, disk, networking) before allowing installation to proceed.
- The Assisted Installer uses a **discovery ISO** that is booted on target hosts to register them with the installer service.
- It supports both **connected** (SaaS at console.redhat.com) and **disconnected** (self-hosted via operator) deployment models.
- Know the distinction between Assisted Installer, Agent-based installer, IPI, and UPI — when to use each method.

