---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/api_overview
source: sources/en-documentation-openshift_container_platform-417-html-api_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:21

## Overview
This is the landing page for the OpenShift Container Platform 4.17 API overview documentation. It serves as an entry point to API reference material for OCP, providing navigation to detailed API documentation. The page itself contains minimal substantive content beyond framing.

## Key Concepts
- OpenShift Container Platform exposes a comprehensive **API** that underpins all platform operations
- The API documentation is versioned per OCP release (this covers **4.17**)
- API docs are available in multi-page, single-page, and PDF formats
- The API is the foundational interface through which all OCP resources (pods, deployments, routes, builds, etc.) are managed

## Commands and Syntax
No specific commands or syntax are provided on this landing page.

## Relationships
- **Kubernetes API**: OCP's API extends the upstream Kubernetes API with additional resource types (Routes, BuildConfigs, DeploymentConfigs, ImageStreams, etc.)
- **oc CLI**: The `oc` command-line tool interacts with these APIs
- **Custom Resources (CRDs)**: Operators extend the API surface with custom resource definitions
- **RBAC**: API access is governed by role-based access control policies

## Exam-Relevant Points
- OpenShift Container Platform builds on and extends the Kubernetes API
- Every `oc` command corresponds to an underlying API call
- Understanding the API group structure (e.g., `apps.openshift.io`, `route.openshift.io`, `build.openshift.io`) is important for RBAC and resource management
- API versions follow the OCP release versioning (docs are version-specific)

