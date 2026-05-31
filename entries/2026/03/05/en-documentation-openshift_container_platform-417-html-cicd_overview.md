---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cicd_overview
source: sources/en-documentation-openshift_container_platform-417-html-cicd_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:39

## Overview
This is the top-level landing page for CI/CD (Continuous Integration / Continuous Delivery) in OpenShift Container Platform 4.17. It serves as an entry point indicating that OpenShift provides several CI/CD solutions, but the page itself contains minimal technical detail—acting as a navigation hub to deeper topics.

## Key Concepts
- OpenShift Container Platform provides **multiple CI/CD solutions** (not just one), indicating a modular approach where users choose the tooling that fits their workflow.
- CI/CD in OpenShift is treated as a first-class platform capability, with its own top-level documentation section.

## Commands and Syntax
None provided on this page—it is a structural overview page.

## Relationships
- **Builds and BuildConfigs** — OpenShift's built-in build system (Source-to-Image, Docker, Custom builds) is one CI/CD mechanism.
- **OpenShift Pipelines (Tekton)** — Cloud-native, Kubernetes-native CI/CD pipeline framework; the primary modern CI/CD solution on OpenShift.
- **OpenShift GitOps (Argo CD)** — Declarative CD solution for managing cluster and application state via Git.
- **Jenkins** — Legacy CI/CD option historically bundled with OpenShift; still supported but being de-emphasized in favor of Tekton.
- **Image Streams and Triggers** — Enable automated rollouts when upstream images change, tying into CI/CD workflows.

## Exam-Relevant Points
- OpenShift provides **several** CI/CD solutions—know the distinction between Pipelines (Tekton), GitOps (Argo CD), Builds, and Jenkins.
- Understand that CI/CD is a platform-level concern in OpenShift, not just an add-on.
- OpenShift Pipelines (Tekton) is the strategic, Kubernetes-native CI/CD direction; Jenkins is the legacy option.

