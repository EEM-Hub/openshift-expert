---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_ibm_power
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_ibm_power.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:50

## Overview
This is the landing page for installing OpenShift Container Platform 4.17 on IBM Power architecture. It serves as an index to the detailed installation guides for deploying OCP on IBM Power systems.

## Key Concepts
- OpenShift Container Platform supports installation on **IBM Power** (ppc64le architecture) as a target platform
- IBM Power is one of several supported installation platforms alongside x86_64, IBM Z, and others
- OCP 4.17 is the version covered by this documentation set
- IBM Power installations follow platform-specific procedures distinct from x86-based installs

## Commands and Syntax
No specific commands are provided on this index page — the actual installation procedures are in sub-pages covering:
- Connected (online) installation methods
- Restricted network (disconnected) installation methods
- Installer-provisioned vs. user-provisioned infrastructure approaches

## Relationships
- **Platform support matrix**: IBM Power is one of several supported architectures (alongside x86_64, IBM Z/LinuxONE, bare metal, AWS, GCP, Azure, vSphere)
- **Installation methods**: Same IPI/UPI distinction applies as on other platforms, but IBM Power typically uses **user-provisioned infrastructure (UPI)**
- **Architecture**: IBM Power uses the `ppc64le` architecture, which affects available Operators, container images, and supported features
- **Multi-architecture clusters**: OCP 4.17 supports heterogeneous clusters that can include Power nodes alongside other architectures

## Exam-Relevant Points
- OpenShift Container Platform **supports IBM Power** as an installation target (ppc64le)
- IBM Power installations are covered from OCP 4.x onward
- Know that IBM Power is a **distinct platform** with its own installation documentation and requirements separate from x86-based deployments
- IBM Power typically requires **user-provisioned infrastructure (UPI)** rather than installer-provisioned infrastructure (IPI)

