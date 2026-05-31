---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_on_oracle_distributed_cloud
source: sources/en-documentation-openshift_container_platform-421-html-installing_on_oracle_dist.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:46

## Overview
This page introduces the installation of OpenShift Container Platform 4.21 on Oracle Distributed Cloud Infrastructure (Oracle DCI). It serves as a landing page for the installation guide, which covers the procedures needed to deploy OCP on Oracle's distributed cloud environment.

## Key Concepts
- **Oracle Distributed Cloud** is a supported installation target for OpenShift Container Platform starting in recent versions (4.21 documented here).
- Oracle Distributed Cloud Infrastructure (DCI) is distinct from standard Oracle Cloud Infrastructure (OCI) — it refers to Oracle's cloud services deployed outside of Oracle's public cloud regions (e.g., at customer data centers or edge locations).
- This is a separate installation path from the standard "Installing on Oracle Cloud Infrastructure (OCI)" workflow.

## Commands and Syntax
- No specific commands or configuration syntax are provided on this landing page. The detailed procedures are in the sub-pages of this guide.

## Relationships
- **Related to**: Installing on Oracle Cloud Infrastructure (OCI) — a sibling installation target using Oracle's public cloud regions.
- **Related to**: Installer-Provisioned Infrastructure (IPI) and User-Provisioned Infrastructure (UPI) — Oracle DCI installations may follow one of these patterns.
- **Related to**: Platform prerequisites, networking, DNS, and load balancer configuration common to all OCP installation methods.
- **Broader context**: One of many supported cloud/infrastructure targets (AWS, Azure, GCP, vSphere, bare metal, OCI, Oracle DCI, etc.).

## Exam-Relevant Points
- Oracle Distributed Cloud is a **distinct** installation target from Oracle Cloud Infrastructure (OCI) in OpenShift documentation.
- This installation path is documented starting with OCP **4.21**, indicating it is a newer supported platform.
- Know that OCP supports Oracle environments in two flavors: standard OCI (public cloud regions) and Oracle Distributed Cloud (distributed/edge deployments).

