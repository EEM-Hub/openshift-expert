---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/adding-user-preferences
source: sources/en-documentation-openshift_container_platform-417-html-web_console-adding-user-p.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:23

## Overview
This page describes how to customize the OpenShift Container Platform web console by setting user preferences. Users can configure defaults for theme, perspective, project, topology view, resource creation method, language, and notifications — all of which persist automatically across sessions.

## Key Concepts
- **User preferences** are per-user settings that customize the web console experience
- Changes to user preferences are **automatically saved** — no explicit save action needed
- Preferences are accessed via the **masthead** under the user profile
- Settings span several sections: **General**, **Language**, **Notifications**, and **Applications**

## Commands and Syntax
No CLI commands — this is entirely a web console operation:

1. Log in to the web console
2. Click user profile in the masthead → user preferences
3. Configure settings across sections:
   - **General**: Theme, Perspective (Administrator/Developer), Project, Topology (graph/list), Create/Edit method (form/YAML)
   - **Language**: Default browser language or explicit language selection
   - **Notifications**: Toggle user-created notifications on Overview page / notification drawer
   - **Applications**: Set default resource type (e.g., Deployment vs. Serverless Deployment)

## Relationships
- **Web console** — parent topic; user preferences customize console behavior
- **Administrator vs. Developer perspective** — the default perspective can be set here
- **Topology view** — graph/list preference set here affects the Developer perspective topology
- **OpenShift Serverless Operator** — when installed, changes the default resource type to Serverless Deployment
- **Projects** — a default working project can be pinned via preferences

## Exam-Relevant Points
- User preferences are **automatically saved** (no save button)
- Two perspectives available: **Administrator** and **Developer**; default can be set or it falls back to last visited
- Two topology views: **graph** and **list**
- Two resource creation methods: **form** and **YAML**
- Default resource type changes based on installed operators (e.g., Serverless Operator → Serverless Deployment)
- Preferences are accessed from the **masthead** (top navigation bar)

