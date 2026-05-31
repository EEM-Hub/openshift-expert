---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_ibm_powervc
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_ibm_powervc.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:45

## Overview
This is the landing page for installing OpenShift Container Platform 4.21 on IBM PowerVC (Power Virtualization Center). It serves as the entry point to the installation guide for deploying OCP on IBM Power infrastructure managed by PowerVC.

## Key Concepts
- **IBM PowerVC** — IBM's virtualization management platform for Power Systems, built on OpenStack. It simplifies VM provisioning and management on IBM Power hardware.
- OpenShift Container Platform supports installation on IBM PowerVC as a distinct installation target (separate from bare-metal Power, IBM Cloud, etc.).
- This applies to OCP version **4.21** (and the documentation is versioned across many releases back to 3.x).

## Commands and Syntax
The landing page itself contains no commands — the actual installation procedures are in sub-pages covering topics like prerequisites, cluster provisioning, and post-install configuration.

## Relationships
- **IBM Power platform family**: Related to other IBM Power installation methods (bare-metal IBM Power, IBM Power VS / Virtual Server on IBM Cloud).
- **OpenStack-based**: PowerVC is built on OpenStack, so installation patterns may share similarities with the "Installing on OpenStack" workflow (e.g., using the IPI or UPI installer with OpenStack APIs).
- **Prerequisites**: Likely connects to networking, DNS, load balancer, and storage configuration topics common to all OCP installations.
- **Post-installation**: Ties into standard OCP post-install tasks (authentication, storage provisioning, operator configuration).

## Exam-Relevant Points
- OpenShift supports IBM PowerVC as an installation target — know that this is a **distinct platform option** from other IBM Power deployment methods.
- PowerVC is OpenStack-based virtualization management for IBM Power Systems — understanding this relationship helps with architecture questions.
- Multi-architecture support: OCP on Power uses `ppc64le` architecture, which is different from the `amd64/x86_64` default.

