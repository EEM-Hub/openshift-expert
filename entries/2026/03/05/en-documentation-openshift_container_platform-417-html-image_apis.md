---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis
source: sources/en-documentation-openshift_container_platform-417-html-image_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:35

## Overview
This is the landing page for the Image APIs reference in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of image-related API objects. The page itself contains minimal content beyond navigation and metadata.

## Key Concepts
- **Image APIs** are a distinct API group in OpenShift Container Platform, separate from upstream Kubernetes
- OpenShift extends Kubernetes with custom API objects for managing container images
- Image API objects have detailed specifications documented in this reference section
- This applies to OCP 4.17 (with docs available across versions 3.0–4.21)

## Commands and Syntax
No commands or syntax are provided on this index page. The actual API object definitions (fields, spec, status) are in the sub-pages.

## Relationships
- **Image APIs** connect to the broader OpenShift API surface alongside other API groups (Build, Route, Project, etc.)
- Image APIs underpin the **ImageStream**, **ImageStreamTag**, **ImageStreamImport**, and **Image** resources that OpenShift uses for its integrated container registry and image management
- Related to **Build APIs** (builds produce images), **Deployment APIs** (deployments consume images via triggers), and the **internal registry**

## Exam-Relevant Points
- OpenShift has its own Image API objects that do not exist in vanilla Kubernetes — this is a key differentiator
- Know the core image API resources: `Image`, `ImageStream`, `ImageStreamTag`, `ImageStreamImage`, `ImageStreamImport`, `ImageStreamMapping`
- Image APIs are part of the `image.openshift.io/v1` API group
- Understanding that this is a platform-level extension (not upstream Kubernetes) is important for certification questions about OpenShift vs. Kubernetes differences

