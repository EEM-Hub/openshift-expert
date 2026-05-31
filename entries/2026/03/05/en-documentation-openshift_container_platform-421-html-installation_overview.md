---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installation_overview
source: sources/en-documentation-openshift_container_platform-421-html-installation_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:42

## Overview
This page serves as the top-level installation overview for OpenShift Container Platform 4.21, providing guidance on the various methods and platforms available for installing OCP clusters.

## Key Concepts
- OpenShift Container Platform 4.21 is the target version documented
- Installation is a major domain area with multiple sub-topics covering different platforms, methods, and configurations
- The installation overview acts as a navigation hub pointing to platform-specific and method-specific installation guides

## Commands and Syntax
No specific commands were present in the extracted page content (the page is a navigational overview).

## Relationships
- Parent topic for all installation-related documentation
- Connects to platform-specific installation guides (AWS, Azure, GCP, bare metal, vSphere, etc.)
- Relates to infrastructure provisioning models: **Installer-Provisioned Infrastructure (IPI)** and **User-Provisioned Infrastructure (UPI)**
- Links to prerequisites, networking, storage, and post-installation configuration topics

## Exam-Relevant Points
- OCP 4.x uses a fundamentally different installation model than 3.x (no Ansible playbooks; uses the `openshift-install` binary)
- Two primary installation approaches: **IPI** (automated, opinionated) and **UPI** (manual, flexible)
- The installation overview is version-specific — always match docs to the target cluster version
- Understanding which installation method applies to which platform is a common exam topic

---

**Note:** The source document extracted was mostly navigation/header content. The substantive installation overview content was not captured. A re-fetch of the full page body would yield richer detail on supported platforms, installation methods, and prerequisites.

