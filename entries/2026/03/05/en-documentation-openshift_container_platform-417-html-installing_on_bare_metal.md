---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_bare_metal
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_bare_metal.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:47

## Overview
This is the landing page for installing OpenShift Container Platform 4.17 on bare metal infrastructure. It serves as the entry point to the full set of bare metal installation procedures, covering methods for deploying OCP directly onto physical servers without a cloud provider or virtualization layer.

## Key Concepts
- **Bare metal installation** deploys OpenShift directly on physical hardware, giving full control over the infrastructure
- OCP 4.17 is the version covered; bare metal install docs exist across many versions (3.x through 4.x)
- Bare metal is one of several supported installation targets (others include AWS, Azure, GCP, vSphere, etc.)
- Installation on bare metal can follow multiple methods: IPI (Installer-Provisioned Infrastructure) and UPI (User-Provisioned Infrastructure)

## Commands and Syntax
*(The landing page itself contains no commands — these are found in the sub-pages covering specific installation methods.)*

## Relationships
- **Installer-Provisioned Infrastructure (IPI)**: Automated bare metal provisioning using the OpenShift installer with BMC/IPMI/Redfish for hardware management
- **User-Provisioned Infrastructure (UPI)**: Manual provisioning where the admin prepares machines, networking, DNS, and load balancers before running the installer
- **Prerequisites**: DNS, DHCP, load balancing, network configuration, and hardware requirements feed into bare metal install
- **Post-installation**: After bare metal install, topics like cluster operators, storage, networking, and day-2 operations apply
- **Related platforms**: Agent-based installer and Assisted Installer also support bare metal targets

## Exam-Relevant Points
- Bare metal is a first-class supported platform for OCP installation
- Know the distinction between IPI and UPI for bare metal — IPI automates hardware provisioning via baseboard management controllers (BMC)
- Bare metal IPI requires Redfish or IPMI-capable hardware for automated provisioning
- The documentation version (4.17) matters — exam questions are version-specific

