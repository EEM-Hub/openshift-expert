---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/jenkins/index
source: sources/en-documentation-openshift_container_platform-417-html-jenkins-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:56

## Overview
This is the top-level landing page for the Jenkins section of OpenShift Container Platform 4.17 documentation. The page itself contains no substantive content — it serves as an index/entry point for Jenkins-related topics in OCP. Jenkins is included as a supported CI/CD tool within the OpenShift ecosystem.

## Key Concepts
- Jenkins is documented as a distinct section within OCP 4.17, indicating it remains a supported (though increasingly deprecated) CI/CD integration.
- The section is titled simply "Jenkins" — separate from the broader Builds or CI/CD documentation areas.
- Available across multiple OCP versions (from 3.x through 4.17), showing long-standing platform support.

## Commands and Syntax
No commands or configuration syntax are present on this landing page.

## Relationships
- **CI/CD Pipelines**: Jenkins historically provided the pipeline engine for OpenShift (via the Jenkins Pipeline Build Strategy).
- **OpenShift Pipelines (Tekton)**: Jenkins is being superseded by Tekton-based OpenShift Pipelines as the recommended CI/CD solution.
- **Builds**: Jenkins integrates with OCP's build system, particularly through the Jenkins agent images and the OpenShift Jenkins Client plugin.
- **Source-to-Image (S2I)**: Jenkins can trigger and consume S2I builds.

## Exam-Relevant Points
- Jenkins is still documented in OCP 4.17 but is on a deprecation path — OpenShift Pipelines (Tekton) is the strategic replacement.
- Know that Jenkins exists as its own documentation section, distinct from the Builds and Pipelines sections.
- The Jenkins images and plugins for OpenShift are provided and maintained by Red Hat (but moving toward community-only support).

