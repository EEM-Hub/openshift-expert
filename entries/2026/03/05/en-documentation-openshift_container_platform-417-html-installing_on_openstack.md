---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installing_on_openstack
source: sources/en-documentation-openshift_container_platform-417-html-installing_on_openstack.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:55

## Overview
This is the landing page for installing OpenShift Container Platform 4.17 on Red Hat OpenStack Platform (RHOSP). It serves as an index to the detailed installation procedures for deploying OCP clusters on OpenStack infrastructure.

## Key Concepts
- OpenShift Container Platform can be installed on **Red Hat OpenStack Platform** as a supported infrastructure provider
- The documentation applies to **OCP 4.17** specifically
- OpenStack is one of several supported installation targets (alongside bare metal, AWS, Azure, GCP, vSphere, etc.)

## Commands and Syntax
No specific commands are present on this landing page — they reside in the sub-pages covering individual installation methods.

## Relationships
- **Parent topic**: OCP Installation — OpenStack is one of many supported platforms
- **Related topics**: OpenStack prerequisites, IPI vs UPI installation methods on OpenStack, networking (Kuryr, OVN), OpenStack credential management, Cinder storage integration
- **Infrastructure provider model**: OpenStack provides compute (Nova), networking (Neutron), storage (Cinder), and identity (Keystone) services that OCP consumes during installation

## Exam-Relevant Points
- OpenStack is a **supported installation target** for OpenShift Container Platform
- Know that OCP on OpenStack supports both **installer-provisioned infrastructure (IPI)** and **user-provisioned infrastructure (UPI)** methods
- The documentation version must match the OCP version being installed (version alignment matters)

---

*Note: This source page is a top-level index with minimal content. The detailed installation procedures, prerequisites, and configuration options are in the child pages.*

