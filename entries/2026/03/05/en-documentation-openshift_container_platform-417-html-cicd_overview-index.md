---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cicd_overview/index
source: sources/en-documentation-openshift_container_platform-417-html-cicd_overview-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:38

## Overview
This is the top-level landing page for CI/CD (Continuous Integration/Continuous Delivery) in OpenShift Container Platform 4.17. It serves as an index page indicating that OpenShift provides several CI/CD solutions, but the page itself contains minimal detail — the substance lives in child pages.

## Key Concepts
- OpenShift Container Platform provides **multiple CI/CD solutions** (not just one), giving users choices based on their workflow needs.
- CI/CD is treated as a first-class concern in OpenShift, with its own top-level documentation section.
- The CI/CD capabilities span across OCP versions from 3.x through 4.17.

## Commands and Syntax
No commands or configuration syntax are presented on this page.

## Relationships
- **Parent topic**: OpenShift Container Platform 4.17 core documentation
- **Expected child topics** (based on OCP domain knowledge):
  - **OpenShift Pipelines** (Tekton-based CI/CD)
  - **OpenShift GitOps** (Argo CD-based GitOps)
  - **Builds / BuildConfigs** (source-to-image, Docker, custom builds)
  - **Jenkins** (legacy CI/CD option via templates)
- This section connects to workload deployment, image management, and developer workflows.

## Exam-Relevant Points
- OpenShift provides **several** CI/CD solutions — expect to know which ones and when to use each.
- Key distinction: **OpenShift Pipelines** (Tekton, cloud-native, Kubernetes-native) vs. **Jenkins** (legacy, template-based).
- **OpenShift GitOps** (Argo CD) handles the CD/deployment side using a GitOps model.
- Builds (S2I, Docker, Custom) are part of the CI/CD story in OpenShift and are tightly integrated with the platform.

