---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/jenkins
source: sources/en-documentation-openshift_container_platform-421-html-jenkins.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:47

## Overview
This is the top-level landing page for the Jenkins section of OpenShift Container Platform 4.21 documentation. The page itself contains no substantive content — it serves as an index/entry point for Jenkins-related topics in OCP. Jenkins is included as a supported CI/CD tool within the OpenShift ecosystem, though it has been deprecated in favor of OpenShift Pipelines (Tekton).

## Key Concepts
- Jenkins is available as a CI/CD solution within OpenShift Container Platform
- OpenShift provides Jenkins images, plugins, and integrations (e.g., the OpenShift Jenkins Client plugin, Jenkins agent images)
- Jenkins has been **deprecated** in OCP in favor of OpenShift Pipelines (Tekton-based)
- The Jenkins documentation still exists in OCP 4.21 for users who continue to use it during migration

## Commands and Syntax
No commands or configuration syntax are present on this landing page.

## Relationships
- **OpenShift Pipelines (Tekton)**: The recommended replacement for Jenkins in OCP
- **Builds**: Jenkins pipelines can trigger and manage OCP builds
- **Source-to-Image (S2I)**: Jenkins images in OCP are built using S2I
- **OAuth**: Jenkins in OCP integrates with the OpenShift OAuth server for authentication
- **Jenkins agents**: OCP provides mechanisms to run Jenkins agents as pods (Kubernetes plugin)

## Exam-Relevant Points
- Jenkins is **deprecated** in OpenShift Container Platform — OpenShift Pipelines (Tekton) is the strategic CI/CD solution
- Jenkins is still documented and available but users are encouraged to migrate
- The Jenkins section exists as a standalone documentation area (not under Builds or CI/CD), reflecting its legacy/transitional status

