---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization/4.21
source: sources/en-documentation-red_hat_openshift_virtualization-421.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:45

## Overview
This is the landing page for Red Hat OpenShift Virtualization 4.21 documentation. It serves as a navigation hub organizing resources into four categories: Use, Migrate, Plan, and Learn. The page itself contains no deep technical content but reveals the product structure and key resource areas.

## Key Concepts
- **OpenShift Virtualization** is a feature of OpenShift Container Platform that enables creating, deploying, and managing virtual machines alongside containers.
- **OpenShift Virtualization Engine** is a separate *edition* of Red Hat OpenShift specifically focused on virtualization workloads (distinct from the full OCP platform).
- **Migration Toolkit for Virtualization (MTV)** is the supported tool for migrating VMs at scale to OpenShift Virtualization from other platforms.
- Available versions span 4.16 through 4.21, indicating active development across multiple releases.
- VM workloads have defined **supported maximums** (VMs per node), meaning capacity planning is a formal concern.

## Commands and Syntax
No commands or configuration syntax on this page — it is purely a documentation index.

## Relationships
- **OpenShift Container Platform 4.21** — OpenShift Virtualization is documented as part of OCP (the virtualization docs live under the OCP 4.21 doc tree).
- **Migration Toolkit for Virtualization (MTV)** — separate product/doc set for migrating VMs into OpenShift Virtualization.
- **OpenShift Virtualization Engine** — a distinct OpenShift edition (lighter weight, virtualization-focused) related to but separate from full OCP.
- **Tuning and Scaling Guide / Architecture Guide** — hosted on the Red Hat Customer Portal (access.redhat.com), not in the standard docs site, indicating these are knowledge-base articles rather than product docs.

## Exam-Relevant Points
- OpenShift Virtualization is integrated into OCP — it is not a standalone product but a capability within the platform.
- Know the distinction between **OpenShift Virtualization** (feature within OCP) and **OpenShift Virtualization Engine** (standalone edition).
- **Migration Toolkit for Virtualization** is the official migration path for bringing VMs into OpenShift Virtualization at scale.
- VM limits are defined per node — be aware that supported maximums exist and are documented.

