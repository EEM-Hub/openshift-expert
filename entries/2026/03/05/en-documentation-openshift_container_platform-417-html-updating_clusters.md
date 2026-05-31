---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/updating_clusters
source: sources/en-documentation-openshift_container_platform-417-html-updating_clusters.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:12

## Overview
This is the landing page for the OpenShift Container Platform 4.17 cluster updating (upgrading) documentation. It introduces the concept that OCP clusters can be updated in-place without taking the cluster offline.

## Key Concepts
- **In-place updates**: OCP cluster updates do not require taking the cluster offline (zero-downtime upgrade model)
- **Update vs. Upgrade**: The terms "updating" and "upgrading" are used interchangeably in OCP documentation
- **Version covered**: OCP 4.17 (though the docs span versions from 3.0 through 4.21)

## Commands and Syntax
No specific commands are included on this index page. The actual update procedures are in sub-pages.

## Relationships
- This is a top-level section under the OCP 4.17 documentation hierarchy
- Sub-topics likely include: update channels, update paths, EUS-to-EUS updates, CLI vs. web console updates, canary rollout updates, and RHEL worker node updates
- Related to **cluster lifecycle management**, **release channels**, and **Cluster Version Operator (CVO)**

## Exam-Relevant Points
- OCP cluster updates are designed to be performed **without taking the cluster offline** — this is a key architectural feature likely tested on certification exams
- Understanding that "update" and "upgrade" mean the same thing in OCP context

