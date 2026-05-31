---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_ibm_z_and_ibm_linuxone
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_ibm_z_and_i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:45

## Overview
This is the landing page for installing OpenShift Container Platform 4.21 on IBM Z and IBM LinuxONE (s390x architecture). It serves as an entry point to the detailed installation guides for deploying OCP on IBM's mainframe platforms.

## Key Concepts
- **IBM Z / IBM LinuxONE**: IBM's mainframe hardware platforms based on the s390x architecture, supported as an installation target for OpenShift Container Platform.
- **Platform support**: OCP 4.21 officially supports installation on IBM Z and IBM LinuxONE, indicating continued mainframe support in current releases.
- **Architecture**: IBM Z uses the s390x CPU architecture, which differs from the more common x86_64 (amd64) and ARM (aarch64) platforms.

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page — detailed procedures are in the sub-pages.

## Relationships
- **Installation methods**: IBM Z installations typically support UPI (User-Provisioned Infrastructure) rather than IPI, since the platform requires manual infrastructure provisioning (LPAR or z/VM setup).
- **Multi-architecture clusters**: IBM Z nodes can participate in multi-architecture compute clusters alongside x86_64 nodes (related to heterogeneous cluster topics).
- **Platform variants**: Parallel to other installation targets (AWS, Azure, GCP, bare metal, VMware, IBM Power, etc.), each with platform-specific considerations.
- **RHCOS**: IBM Z installations use Red Hat Enterprise Linux CoreOS images built for s390x.

## Exam-Relevant Points
- OpenShift Container Platform supports installation on IBM Z and IBM LinuxONE — know that s390x is a supported architecture.
- IBM Z installations use **User-Provisioned Infrastructure (UPI)** — IPI is not available for this platform.
- IBM Z deployments can run on **z/VM**, **LPAR (Logical Partitions)**, or **KVM on IBM Z**.
- This is a distinct installation path from x86_64 bare metal or cloud-based installations, with platform-specific prerequisites (z/VM or LPAR configuration, network setup, disk provisioning via DASD or FCP/SCSI).

