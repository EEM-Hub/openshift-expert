---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/images/index
source: sources/en-documentation-openshift_container_platform-417-html-images-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:37

## Overview
This is the landing page for the **Images** section of OpenShift Container Platform 4.17 documentation. It covers creating and managing container images, imagestreams, and templates within OpenShift.

## Key Concepts
- **Images** — Container images are the fundamental deployment unit in OpenShift; they package application code with all dependencies
- **ImageStreams** — An OpenShift abstraction that provides a stable pointer to container images, enabling automatic rollouts when underlying images change
- **Templates** — Parameterized sets of OpenShift resources that can be instantiated to create applications; covered alongside images in this doc section

## Commands and Syntax
*(The landing page itself contains no commands — these are covered in sub-pages.)*

## Relationships
- **Builds** — Images are produced by the build system (BuildConfigs, S2I, Docker builds)
- **Deployments** — Deployments reference images (often via imagestreams) to run workloads
- **Image Registry** — OpenShift's integrated registry stores and serves images; imagestreams typically reference images in this registry or external registries
- **Templates** — Templates bundle multiple resource definitions (including those referencing images) into reusable blueprints
- **ImageStream Tags / Image Policies** — Sub-topics that control how images are referenced, pulled, and promoted across environments

## Exam-Relevant Points
- Know the difference between a **container image** and an **imagestream** — imagestreams add a layer of indirection that enables automatic updates and rollback
- Understand that imagestreams can point to images in the **internal registry** or **external registries**
- Templates are an OpenShift-specific mechanism for deploying parameterized sets of resources (distinct from Helm charts)
- This section applies to OCP 4.17; image management concepts are core exam topics for EX280 (Red Hat Certified Specialist in OpenShift Administration)

