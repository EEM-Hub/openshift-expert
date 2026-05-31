---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/updating_clusters
source: sources/en-documentation-openshift_container_platform-421-html-updating_clusters.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:59

## Overview
This is the landing page for the OpenShift Container Platform 4.21 cluster updating (upgrading) documentation. It introduces the concept that OCP clusters can be updated in-place without taking the cluster offline.

## Key Concepts
- **In-place updates**: OCP cluster updates do not require taking the cluster offline (zero-downtime upgrade model).
- **Update vs. Upgrade**: The terms "updating" and "upgrading" are used interchangeably in OCP documentation.
- **Version covered**: OpenShift Container Platform 4.21.

## Commands and Syntax
No specific commands or syntax are provided on this landing page — the detailed procedures are in sub-pages.

## Relationships
- This is the top-level entry point for all cluster update topics, which likely include:
  - Update channels and versioning
  - Web console and CLI update procedures
  - EUS-to-EUS updates
  - Canary rollout (worker node update strategies)
  - Machine config pool pausing
  - Update prerequisites and health checks
- Relates to **cluster lifecycle management**, **release channels**, and **Over-the-Air (OTA) updates**.
- Connected to **Operator Lifecycle Manager (OLM)** since Operators are updated as part of cluster updates.

## Exam-Relevant Points
- OCP cluster updates are **non-disruptive** — the cluster remains online during the update process.
- The update process is described as "simple," reflecting OCP's design for automated, managed updates (control plane first, then worker nodes).
- Understanding the distinction between minor version updates (e.g., 4.20 → 4.21) and z-stream updates (e.g., 4.21.1 → 4.21.2) is typically exam-relevant, though not detailed on this page.

