---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_ibm_power/preparing-to-install-on-ibm-power
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_ibm_power-p.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:50

## Overview
This page describes the two supported methods for installing OpenShift Container Platform 4.17 on IBM Power infrastructure, distinguishing between standard and restricted/disconnected network installations.

## Key Concepts
- OpenShift can be installed on **user-provisioned IBM Power infrastructure** (UPI) — there is no IPI option for IBM Power
- Two installation methods are available:
  - **Standard installation** — requires internet connectivity to pull installation content
  - **Restricted/disconnected network installation** — uses an internal mirror of installation release content; no active internet connection required
- Restricted network installs allow organizations to control which container images are used, enforcing policies on external content

## Commands and Syntax
No commands or configuration syntax are provided on this page — it serves as an index pointing to detailed installation procedures.

## Relationships
- **IBM Power platform** — one of several supported infrastructure platforms alongside bare metal, AWS, Azure, GCP, VMware, IBM Z, etc.
- **Restricted network installation** — connects to the broader concept of mirrored/disconnected installs, which also applies to other platforms
- **User-provisioned infrastructure (UPI)** — IBM Power only supports UPI, unlike cloud platforms that also offer installer-provisioned infrastructure (IPI)

## Exam-Relevant Points
- IBM Power supports **only user-provisioned infrastructure (UPI)** installations — no IPI
- There are exactly **two** installation methods for IBM Power: standard and restricted network
- Restricted network installs require an **internal mirror** of the release content
- Restricted network installs serve two purposes: (1) environments without internet access, and (2) enforcing organizational controls on container image sources

