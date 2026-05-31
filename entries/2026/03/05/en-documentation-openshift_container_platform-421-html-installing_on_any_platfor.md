---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_any_platform
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_any_platfor.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:43

## Overview
This is a landing page for installing OpenShift Container Platform 4.21 on any platform (also known as "platform-agnostic" or "bare metal/UPI" installation). The page itself contains minimal content — it serves as an entry point to the detailed installation procedures for deploying OCP on infrastructure that isn't a specific supported cloud provider or virtualization platform.

## Key Concepts
- **"Any platform" installation** refers to deploying OpenShift on infrastructure that doesn't have a dedicated installation method (i.e., not AWS, Azure, GCP, vSphere, etc.)
- This approach is used when the target infrastructure lacks native OpenShift integration or when you need full control over provisioning
- Applies to OCP version **4.21** (latest documented version as of this source)
- This is a **platform-agnostic** method — the installer does not manage or provision infrastructure

## Commands and Syntax
No commands or configuration syntax were present in this landing page. The substantive content (installation steps, manifests, ignition configs) would be in the sub-pages.

## Relationships
- Related to **User-Provisioned Infrastructure (UPI)** installation method — the user provisions compute, networking, and storage
- Connects to **Ignition configs** and **install-config.yaml** — the core artifacts for any OCP installation
- Relates to **bootstrap process** — the standard OCP bootstrap sequence applies regardless of platform
- Contrasts with **Installer-Provisioned Infrastructure (IPI)** where the installer manages cloud resources directly
- Relevant to **bare metal**, **edge**, and **custom infrastructure** deployment scenarios

## Exam-Relevant Points
- OpenShift can be installed on **any platform**, not just supported cloud providers — this is the UPI/platform-agnostic path
- The "any platform" method requires the administrator to provision all infrastructure components manually (DNS, load balancers, compute, networking)
- Version compatibility matters — documentation is version-specific (4.21 shown here, with versions back to 3.0 available)
- This installation method gives maximum flexibility but requires more operational knowledge than IPI

