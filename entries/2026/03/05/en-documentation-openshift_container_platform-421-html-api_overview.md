---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/api_overview
source: sources/en-documentation-openshift_container_platform-421-html-api_overview.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:35

## Overview
This is the top-level landing page for the OpenShift Container Platform 4.21 API documentation. It serves as an index/entry point to the API reference material but contains minimal substantive content itself.

## Key Concepts
- OpenShift Container Platform exposes its functionality through a comprehensive set of APIs
- The API documentation is versioned alongside the platform (this covers version 4.21)
- API docs are available in multi-page, single-page, and PDF formats
- The API surface spans multiple versions of OCP (from 3.x through 4.21)

## Commands and Syntax
No commands or syntax provided on this landing page — the substantive API details are in sub-pages.

## Relationships
- **API groups**: The API overview leads to detailed documentation for individual API resources (Pods, Deployments, Routes, BuildConfigs, etc.)
- **Kubernetes API**: OCP APIs extend the upstream Kubernetes API with additional resources (Routes, DeploymentConfigs, BuildConfigs, ImageStreams, etc.)
- **oc CLI**: The `oc` CLI tool interacts with these APIs; understanding the API structure helps with `oc explain`, `oc get --raw`, and custom tooling
- **Operators**: Many OCP features are managed through Custom Resources defined via these APIs

## Exam-Relevant Points
- OpenShift extends the Kubernetes API with platform-specific resource types
- API versioning matters — resources may be in different API groups (e.g., `apps.openshift.io/v1`, `route.openshift.io/v1`)
- The API is the authoritative interface; both the web console and `oc` CLI are clients of it

