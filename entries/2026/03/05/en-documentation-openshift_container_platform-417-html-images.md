---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images
source: sources/en-documentation-openshift_container_platform-417-html-images.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:40

## Overview
This is the landing page for the **Images** section of OpenShift Container Platform 4.17 documentation. It covers creating and managing images, imagestreams, and templates. The page itself contains no substantive technical content — it serves as an index to sub-topics.

## Key Concepts
- **Images** — Container images are the deployable artifacts in OpenShift; this section covers their creation and management.
- **ImageStreams** — An OpenShift-specific abstraction that provides a virtual view of related images, enabling tagging, rollback, and trigger-based updates without hardcoding image references.
- **Templates** — Predefined sets of OpenShift objects that can be parameterized and instantiated to create applications; covered alongside images in this doc section.

## Commands and Syntax
None provided on this index page. Sub-pages would contain specific `oc` commands for image and imagestream management (e.g., `oc import-image`, `oc tag`, `oc new-app --template`).

## Relationships
- **Builds** — Images are produced by the build system (BuildConfigs, S2I, Dockerfile builds).
- **Deployments** — Deployments reference images, often via imagestreams, enabling automatic rollouts on image changes.
- **Image Registry** — The integrated OpenShift image registry stores and serves images referenced by imagestreams.
- **Templates** — Templates bundle multiple resource definitions (including image references) for repeatable application deployment.

## Exam-Relevant Points
- Understand the distinction between a container **image** and an **imagestream** — imagestreams are an OpenShift abstraction, not a Kubernetes-native concept.
- Know that imagestreams can trigger redeployments when the underlying image changes.
- Templates are an OpenShift-specific mechanism for parameterized resource creation (distinct from Helm charts or Kustomize).
- This section applies to OCP 4.17; imagestream behavior has been stable across 4.x versions.

