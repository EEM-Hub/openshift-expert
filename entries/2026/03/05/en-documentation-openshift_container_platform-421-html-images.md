---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/images
source: sources/en-documentation-openshift_container_platform-421-html-images.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:41

## Overview
This is the landing page for the Images section of OpenShift Container Platform 4.21 documentation. It covers creating and managing images, imagestreams, and templates within OpenShift Container Platform.

## Key Concepts
- **Images** — Container images are the fundamental deployment unit in OpenShift; they package application code with all dependencies
- **ImageStreams** — An OpenShift-specific abstraction that provides a stable pointer to container images, enabling automatic updates and rollbacks when underlying images change
- **Templates** — Reusable definitions for creating sets of OpenShift resources with parameterized values

## Commands and Syntax
*(No specific commands on this index page — commands are in sub-pages covering image and imagestream management.)*

## Relationships
- **Builds** — Build configurations produce images that are tracked via imagestreams
- **Deployments** — Deployments reference imagestreams; imagestream tag changes can trigger automatic rollouts
- **Registries** — Images are stored in the integrated OpenShift registry or external registries; imagestreams abstract over registry locations
- **Templates** — Templates combine multiple resource definitions (including imagestreams) into reusable, parameterized packages

## Exam-Relevant Points
- ImageStreams are a core OpenShift concept that distinguishes it from plain Kubernetes — know what they provide (indirection, tag-based tracking, trigger-based updates)
- Understand the difference between an image, an imagestream, and an imagestream tag
- Templates are an OpenShift-native mechanism for parameterized resource creation (distinct from Helm charts or Kustomize)
- Images and imagestreams are managed at the project/namespace level

