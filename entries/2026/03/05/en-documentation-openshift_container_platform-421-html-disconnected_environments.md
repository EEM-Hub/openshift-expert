---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/disconnected_environments
source: sources/en-documentation-openshift_container_platform-421-html-disconnected_environments.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:38

## Overview
This page is the landing page for OpenShift Container Platform 4.21 documentation on **disconnected environments** — clusters installed and operated without direct internet access. It serves as an entry point to guides on installing, managing, and configuring OCP in air-gapped or restricted-network scenarios.

## Key Concepts
- **Disconnected environment**: An OpenShift cluster deployment where nodes have no direct internet connectivity (also called air-gapped or restricted-network installations).
- Disconnected environments require special procedures for installation, management, and configuration since the cluster cannot pull images or updates from public registries directly.
- This is a top-level documentation section in OCP 4.21, indicating it is a first-class supported deployment model.

## Commands and Syntax
No specific commands are provided on this landing page — it acts as a navigation hub to sub-topics covering mirroring, installation, and cluster management in disconnected mode.

## Relationships
- **Installation**: Disconnected installs require mirrored registries and special install-config settings.
- **Image mirroring**: `oc-mirror` or `oc adm catalog mirror` are used to populate a local registry with required images.
- **Operator Lifecycle Manager (OLM)**: Operator catalogs must be mirrored for disconnected use.
- **Update/upgrade paths**: Clusters must reference a local update graph (Cincinnati) or use `oc adm upgrade` with mirrored content.
- **Registry configuration**: `ImageContentSourcePolicy` (ICSP) or `ImageDigestMirrorSet` (IDMS) redirect image pulls to the mirror.

## Exam-Relevant Points
- Disconnected/air-gapped installation is a distinct and testable deployment topology in OCP certification exams.
- Understanding the end-to-end workflow — mirror registry setup, image mirroring, install-config customization, and ongoing content management — is critical.
- Know that OCP 4.21 treats disconnected environments as a dedicated documentation section, reflecting its importance in enterprise and government deployments.
- Be aware that both initial installation and day-2 operations (updates, operator installation) require mirrored content in disconnected environments.

