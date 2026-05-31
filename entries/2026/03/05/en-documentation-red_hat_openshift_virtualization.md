---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/
source: sources/en-documentation-red_hat_openshift_virtualization.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:45

## Overview
This is the landing page for Red Hat OpenShift Virtualization 4.21 documentation. It serves as a navigation hub organizing resources into four categories: Use, Migrate, Plan, and Learn. The page itself contains no deep technical content but reveals the product structure and key resource areas.

## Key Concepts
- **OpenShift Virtualization** is a feature of OpenShift Container Platform that enables creating, deploying, and managing virtual machines alongside containers.
- **OpenShift Virtualization Engine** is a separate *edition* of Red Hat OpenShift — a distinct product offering focused on virtualization workloads.
- **Migration Toolkit for Virtualization (MTV)** is the supported tool for migrating VMs at scale to OpenShift Virtualization from other platforms.
- Product versioning tracks OpenShift Container Platform versions (4.16–4.21 shown), meaning OpenShift Virtualization releases are coupled to OCP releases.
- VM workloads have defined **supported maximums** (VMs per node), documented as part of the platform's tuning and scaling guidance.

## Commands and Syntax
No commands or configuration syntax are present on this page — it is a documentation index.

## Relationships
- **OpenShift Container Platform**: OpenShift Virtualization is a component/feature within OCP; its docs live under the OCP 4.21 documentation tree.
- **Migration Toolkit for Virtualization (MTV)**: Separate product/tooling for migrating existing VMs into the platform.
- **OpenShift Virtualization Engine**: A standalone OpenShift edition; distinct from running virtualization as a feature within full OCP.
- **Tuning & Scaling / Architecture Guides**: Planning resources hosted on the Red Hat Customer Portal (access.redhat.com), separate from the main docs site.

## Exam-Relevant Points
- OpenShift Virtualization version numbers align with OCP version numbers (e.g., 4.21).
- There is a distinction between **OpenShift Virtualization** (feature within OCP) and **OpenShift Virtualization Engine** (standalone edition) — know which is which.
- **Migration Toolkit for Virtualization** is the official migration path for bringing VMs into OpenShift Virtualization at scale.
- Supported VM maximums per node are a defined, documented limit — expect questions about platform limits and where to find them.

