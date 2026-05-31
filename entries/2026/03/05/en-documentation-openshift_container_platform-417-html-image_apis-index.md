---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/image_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-image_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:35

## Overview
This is the landing page for the Image APIs reference in OpenShift Container Platform 4.17. It serves as an index to the API objects related to container images and their detailed specifications. The actual API object details (Image, ImageStream, ImageStreamTag, ImageStreamImport, ImageStreamMapping, etc.) are linked from this page but not included in the provided content.

## Key Concepts
- **Image APIs** are a category of OpenShift-specific API objects that extend Kubernetes to manage container images
- These APIs are part of the OpenShift Container Platform (not upstream Kubernetes)
- The reference covers API object specifications — fields, types, and structure
- Available across OCP versions from 3.x through 4.17

## Commands and Syntax
No commands or syntax included on this index page. The individual API object pages would contain resource definitions and `oc` command examples.

## Relationships
- **Image Streams**: The core abstraction — Image APIs power ImageStream, ImageStreamTag, and related objects
- **Build APIs**: Builds produce images tracked by these APIs
- **Deployment APIs**: Deployments reference images managed through these APIs
- **Registry**: Image APIs interact with the internal OpenShift container registry
- **RBAC**: Access to image resources is governed by OpenShift RBAC policies

## Exam-Relevant Points
- Image APIs are **OpenShift-specific extensions** to the Kubernetes API (not available in vanilla Kubernetes)
- Understanding the distinction between an `Image` (immutable manifest) and an `ImageStream` (a pointer/abstraction layer) is fundamental
- Image APIs are grouped as their own API category in OpenShift documentation, separate from Build, Deploy, and other API groups

