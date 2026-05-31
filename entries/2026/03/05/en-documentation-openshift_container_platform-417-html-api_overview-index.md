---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/api_overview/index
source: sources/en-documentation-openshift_container_platform-417-html-api_overview-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:20

## Overview
This is the landing page for the OpenShift Container Platform 4.17 API overview documentation. It serves as an entry point to the API reference material but contains minimal substantive content itself — it primarily links to the detailed API documentation sections.

## Key Concepts
- OpenShift Container Platform exposes its functionality through a comprehensive **REST API**
- The API documentation covers OCP version **4.17** (with docs available across versions 3.0–4.21)
- The API overview is maintained by the **Red Hat OpenShift Documentation Team**
- Documentation is available in **multi-page**, **single-page**, and **PDF** formats

## Commands and Syntax
No commands or syntax are provided on this landing page. The actual API endpoints and usage are documented in sub-pages.

## Relationships
- **Kubernetes API**: OCP's API extends the upstream Kubernetes API with additional resources (Routes, DeploymentConfigs, BuildConfigs, etc.)
- **oc CLI**: The `oc` command-line tool is the primary client for interacting with the OCP API
- **OAuth/Authentication**: API access is governed by OCP's authentication and authorization mechanisms
- **Operators**: Many OCP APIs are provided by Operators via Custom Resource Definitions (CRDs)

## Exam-Relevant Points
- OpenShift Container Platform is **API-driven** — all cluster operations can be performed via the API
- The API is versioned and version-specific documentation exists for each OCP release
- Understanding the API structure is foundational for topics like automation, CI/CD integration, and custom controller development

