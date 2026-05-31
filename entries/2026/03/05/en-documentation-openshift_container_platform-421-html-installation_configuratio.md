---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installation_configuration
source: sources/en-documentation-openshift_container_platform-421-html-installation_configuratio.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:41

## Overview
This is the landing page for the OpenShift Container Platform 4.21 "Installation configuration" documentation section. It covers cluster-wide configuration performed during the initial installation of an OpenShift cluster. The page itself is a top-level index; the substantive content lives in its sub-pages.

## Key Concepts
- **Installation configuration** refers to cluster-wide settings applied at install time, not post-install day-2 operations.
- OCP 4.21 is the version documented here; installation configuration concepts apply across the 4.x line but details may vary by version.
- Configuration at install time is distinct from post-install configuration — choices made here shape the cluster's initial state and can be difficult or impossible to change later.

## Commands and Syntax
No specific commands or syntax are present on this landing page. Sub-pages cover:
- `install-config.yaml` customization
- Platform-specific installation parameters
- Network, storage, and identity provider configuration during install

## Relationships
- **Parent topic**: Installation (the broader process of deploying an OCP cluster)
- **Related topics**: `install-config.yaml` structure, supported platforms (AWS, Azure, GCP, vSphere, bare metal, etc.), networking (OVN-Kubernetes, OpenShift SDN), cluster operators, day-2 configuration
- This section sits between "Installing" (choosing a method/platform) and "Post-installation configuration" (changes after the cluster is running)

## Exam-Relevant Points
- Understand that OCP installation configuration is **declarative** — defined in `install-config.yaml` before the installer runs.
- Know the distinction between install-time configuration (immutable or hard to change) vs. day-2 configuration (can be modified on a running cluster).
- The installation configuration scope is **cluster-wide** — it affects all nodes and core infrastructure components.

