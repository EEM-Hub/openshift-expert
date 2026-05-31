---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/cicd_overview
source: sources/en-documentation-openshift_container_platform-421-html-cicd_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:37

## Overview
This is the top-level landing page for CI/CD in OpenShift Container Platform 4.21. It serves as an index pointing to the various CI/CD solutions available within the platform. The page itself contains minimal content beyond stating that OpenShift provides several CI/CD solutions.

## Key Concepts
- OpenShift Container Platform provides **multiple CI/CD solutions**, not a single prescribed approach
- The primary CI/CD technologies in OpenShift include:
  - **OpenShift Pipelines** (based on Tekton) — cloud-native, Kubernetes-native CI/CD pipelines
  - **OpenShift GitOps** (based on Argo CD) — declarative GitOps-based continuous delivery
  - **Builds / BuildConfigs** — OpenShift's built-in mechanism for building container images (Source-to-Image, Dockerfile, Custom builds)
  - **Jenkins** (legacy/deprecated path) — previously bundled Jenkins for CI/CD, now de-emphasized in favor of Pipelines and GitOps

## Commands and Syntax
No commands are provided on this landing page. Commands and configuration are found in the child pages for each CI/CD solution.

## Relationships
- **OpenShift Pipelines** → Tekton operator, installed via OperatorHub
- **OpenShift GitOps** → Argo CD operator, installed via OperatorHub
- **Builds** → BuildConfig resources, ImageStreams, Source-to-Image (S2I)
- Connects to **Operators** (CI/CD tools are installed as operators)
- Connects to **Image Registry** (build outputs are pushed to the integrated registry)
- Connects to **Routes/Services** (for webhook triggers from Git repositories)

## Exam-Relevant Points
- Know that OpenShift offers **multiple** CI/CD approaches — Pipelines (Tekton), GitOps (Argo CD), and Builds (S2I/Dockerfile)
- **OpenShift Pipelines** is the strategic, Kubernetes-native CI/CD solution (Tekton-based)
- **OpenShift GitOps** is the strategic CD solution (Argo CD-based)
- Jenkins on OpenShift is a **legacy** approach; the platform has shifted toward Pipelines and GitOps
- Both Pipelines and GitOps are installed as **Operators** from OperatorHub
- **Builds and BuildConfigs** are OpenShift-native resources (not present in upstream Kubernetes)

