---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/migrating_from_version_3_to_4
source: sources/en-documentation-openshift_container_platform-421-html-migrating_from_version_3_.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:48

## Overview
This is the landing page for the OpenShift Container Platform 3-to-4 migration guide. It covers the process of migrating clusters from OCP version 3 to version 4, which represents a major architectural shift (from standalone masters/nodes to an operator-driven, immutable infrastructure model).

## Key Concepts
- **Major version migration (3 → 4)**: This is not an in-place upgrade — OCP 3 and OCP 4 have fundamentally different architectures
- **OCP 4 architecture changes**: Operator-based management, immutable RHCOS nodes, different installation model (IPI/UPI), and a new cluster lifecycle
- **Migration (not upgrade)**: The terminology is "migrating" rather than "upgrading," reflecting that this is a rebuild-and-move process, not an incremental update
- The guide applies to OCP 4.21 as the target version

## Commands and Syntax
No specific commands are present on this index page — the actual migration procedures are in sub-pages.

## Relationships
- **Cluster installation**: Migration requires standing up a new OCP 4 cluster, so installation documentation is a prerequisite
- **MTC (Migration Toolkit for Containers)**: The primary tool used to migrate workloads from OCP 3 to OCP 4 (covered in sub-pages)
- **Storage and networking**: Migration involves re-provisioning storage (PVs) and reconfiguring networking, connecting to storage and networking topics
- **Operators**: OCP 4's operator model replaces many OCP 3 manual configurations, connecting to Operator Lifecycle Manager topics
- **Authentication and RBAC**: Identity providers and role bindings must be reconfigured for OCP 4

## Exam-Relevant Points
- OCP 3 to 4 is a **migration, not an in-place upgrade** — this distinction is frequently tested
- The Migration Toolkit for Containers (MTC) is the supported tool for migrating application workloads
- OCP 4 uses **RHCOS** (Red Hat Enterprise Linux CoreOS) for control plane nodes, replacing the traditional RHEL-based masters in OCP 3
- Understanding the architectural differences between OCP 3 and OCP 4 (operators, immutable infrastructure, automated installation) is fundamental exam knowledge

