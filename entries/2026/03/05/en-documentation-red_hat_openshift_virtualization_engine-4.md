---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_virtualization_engine/4
source: sources/en-documentation-red_hat_openshift_virtualization_engine-4.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:45

## Overview
Red Hat OpenShift Virtualization Engine is a dedicated edition of Red Hat OpenShift focused on running virtual machines. This is a top-level documentation landing page for version 4, providing links to overview docs, installation guides, and related products rather than deep technical content itself.

## Key Concepts
- **OpenShift Virtualization Engine** is a distinct *edition* of Red Hat OpenShift — not just an operator or feature, but a separately packaged product
- It is purpose-built for virtualization workloads on OpenShift
- The actual product documentation (installation, usage, release notes) lives under the **OpenShift Container Platform** docs at the "virtualization" section, indicating tight coupling with OCP
- Installation is done via the **Assisted Installer for OpenShift Container Platform**, suggesting it follows standard OCP cluster deployment paths

## Commands and Syntax
No commands or configuration syntax on this page — it is a documentation index/portal.

## Relationships
- **OpenShift Container Platform**: OVE is an edition of OCP; its product docs are hosted under OCP's virtualization section
- **Migration Toolkit for Virtualization (MTV)**: Used to migrate VMs from **VMware vSphere** or **Red Hat Virtualization (RHV)** into OpenShift Virtualization Engine
- **Red Hat Advanced Cluster Management (RHACM)**: Provides multi-cluster management, security policies, and compliance for OVE clusters
- **Red Hat Ansible Automation Platform**: Manages full VM lifecycle — provisioning, patching, configuration enforcement, and migration
- **Assisted Installer**: The recommended installation method for OVE clusters

## Exam-Relevant Points
- OpenShift Virtualization Engine is a **separate edition/product**, not synonymous with the "OpenShift Virtualization" operator — know the distinction
- Migration paths supported: **VMware vSphere** and **Red Hat Virtualization** → OVE (via Migration Toolkit for Virtualization)
- The Assisted Installer is the documented installation method for OVE
- Ansible Automation Platform covers the full VM lifecycle: **provisioning → patching → configuration → migration**
- RHACM provides **single-console management** with **built-in security policies** for compliance

