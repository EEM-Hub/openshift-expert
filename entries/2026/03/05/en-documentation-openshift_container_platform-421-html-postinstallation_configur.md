---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/postinstallation_configuration
source: sources/en-documentation-openshift_container_platform-421-html-postinstallation_configur.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:54

## Overview
This is the landing page for OpenShift Container Platform 4.21 postinstallation configuration, also referred to as "Day 2 operations." It serves as an index to detailed instructions and guidance on tasks performed after the initial cluster installation is complete.

## Key Concepts
- **Postinstallation configuration** = "Day 2 operations" — tasks performed after the cluster is installed and running
- Day 2 operations are distinct from Day 0 (planning) and Day 1 (installation) activities
- Applies to OpenShift Container Platform 4.21 (pattern consistent across 3.x–4.x releases)

## Commands and Syntax
No specific commands on this index page. Subtopics typically include:
- Configuring cluster networking, storage, registry
- Adding compute nodes / machine sets
- Configuring authentication and authorization (OAuth, RBAC)
- Setting up monitoring, logging, alerting
- Configuring image registry storage
- Applying cluster-wide proxy or certificate settings

## Relationships
- **Prerequisite**: Installation must be complete (IPI, UPI, or assisted installer)
- **Feeds into**: Ongoing Day 2 cluster administration and operations
- **Related topics**: Cluster operators, machine management, networking (SDN/OVN-Kubernetes), storage (CSI drivers, PVs), authentication (OAuth providers), monitoring stack, image registry configuration

## Exam-Relevant Points
- Know the distinction between Day 1 (installation) and Day 2 (postinstallation/ongoing operations) activities
- Postinstallation tasks are a major exam domain — expect questions on configuring identity providers, persistent storage, networking policies, and node scaling after initial install
- Understanding which configurations require cluster restart vs. are applied dynamically is commonly tested

