---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/odc-deleting-applications
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-odc.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:34



## Overview
This page covers how to delete applications in OpenShift Container Platform 4.17 using the Developer perspective's Topology view in the web console.

## Key Concepts
- Deleting an application removes it and **all associated components**
- Deletion is performed through the **Topology** view in the **Developer** perspective
- A confirmation dialog requires typing the application name to confirm deletion (safety measure)
- Two UI methods exist: the Actions menu or right-click context menu

## Commands and Syntax
No CLI commands covered. This is a web console procedure only:

1. Open **Topology** view in **Developer** perspective
2. Click the application → **Actions** → **Delete Application**
3. Type the application name to confirm → click **Delete**

Alternative: Right-click the application → **Delete Application**

## Relationships
- Related to **application creation** workflows (S2I, Developer perspective)
- Part of the **Building applications** documentation section
- Connects to **Topology view** concepts in the Developer perspective
- Related to project/namespace resource management

## Exam-Relevant Points
- Deleting an application deletes **all associated components** (not just the top-level resource)
- Deletion requires name confirmation — a safety mechanism
- This operation is available in the **Developer** perspective (not Administrator)
- The **Topology** view is the primary UI for managing application lifecycle in the Developer perspective

