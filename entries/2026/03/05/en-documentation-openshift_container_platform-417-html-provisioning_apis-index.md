---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:31

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Provisioning APIs reference guide. It serves as an index to the API objects used for provisioning (bare-metal and infrastructure node provisioning) in OpenShift. The page itself contains no substantive technical content — it is a navigation entry point.

## Key Concepts
- **Provisioning APIs** are a distinct API group in OpenShift focused on infrastructure provisioning, particularly bare-metal host lifecycle management.
- These APIs are part of the `metal3.io` API group, powering the Metal³ (bare-metal operator) integration in OpenShift.
- Key API objects typically documented under this group include:
  - **BareMetalHost** — represents a physical server to be provisioned
  - **Provisioning** — cluster-scoped resource configuring the provisioning service (Ironic)
  - **HardwareData** — hardware inventory discovered during inspection
  - **PreprovisioningImage** — boot images used during provisioning

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The detailed API specifications are available in the linked sub-pages.

## Relationships
- Connects to **bare-metal IPI (Installer-Provisioned Infrastructure)** installations where OpenShift manages physical hardware.
- Related to the **Metal³ operator** and **Ironic** provisioning service that run in the `openshift-machine-api` namespace.
- Overlaps with **Machine API** — BareMetalHosts are linked to Machine objects for lifecycle management.
- Related to **Cluster Baremetal Operator (CBO)** which manages the provisioning infrastructure.

## Exam-Relevant Points
- Provisioning APIs are specific to **bare-metal deployments** — they do not apply to cloud-based (AWS, Azure, GCP) or virtualized installations.
- The provisioning service (Ironic) is deployed automatically during bare-metal IPI installations.
- Understanding that OpenShift uses Metal³/Ironic for bare-metal provisioning is foundational knowledge for infrastructure management topics.
- This is a 4.17 reference — API versions and available fields may differ across OCP versions.

