---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_dev_spaces/3.26
source: sources/en-documentation-red_hat_openshift_dev_spaces-326.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:06

## Overview
This is the landing page for Red Hat OpenShift Dev Spaces 3.26 documentation. It serves as a navigation hub pointing to the release notes, administration guide, and user guide. The page itself contains minimal technical content, functioning primarily as an index.

## Key Concepts
- **Red Hat OpenShift Dev Spaces** is a developer workspace product that runs on OpenShift, providing cloud-based development environments (based on Eclipse Che).
- Version 3.26 is the current documented release, with a long version history stretching back to 3.0.
- Documentation is organized into three categories:
  - **Release Notes** — new features, bug fixes, known issues
  - **Administration Guide** — installing, configuring, and managing Dev Spaces on an OpenShift cluster
  - **User Guide** — day-to-day usage of Dev Spaces workspaces

## Commands and Syntax
None provided on this page (content resides in the linked sub-documents).

## Relationships
- **OpenShift Container Platform**: Dev Spaces is deployed on top of OpenShift and depends on the cluster's infrastructure (operators, networking, storage).
- **Eclipse Che**: Dev Spaces is Red Hat's productized, supported distribution of Eclipse Che.
- **Operators/OLM**: Dev Spaces is typically installed via the Operator Lifecycle Manager on OpenShift.
- **Devfiles**: Workspace configurations in Dev Spaces use the devfile specification.

## Exam-Relevant Points
- Dev Spaces is a **separately documented product** from OpenShift Container Platform itself — it has its own version numbering (3.x) independent of OCP versions.
- Know that Dev Spaces provides **browser-based, containerized development environments** running inside OpenShift.
- Administration and usage are distinct concerns — cluster admins install/configure Dev Spaces; developers consume workspaces.
- This is a lightweight topic for the core OCP exam but may appear in questions about developer tooling on OpenShift.

