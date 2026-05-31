---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/registry/index
source: sources/en-documentation-openshift_container_platform-417-html-registry-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:36

## Overview
This is the top-level landing page for the OpenShift Container Platform 4.17 Registry documentation section. It introduces the registry configuration and management topic, covering both the internal (integrated) registry and general registry concepts associated with OpenShift Container Platform.

## Key Concepts
- OpenShift Container Platform includes an **internal (integrated) container image registry** that can be configured and managed by cluster administrators.
- The registry documentation covers both **configuring** and **managing** the internal registry.
- There is a distinction between the **internal registry** (built into the platform) and **external registries** that OpenShift can interact with.
- This is a parent topic that branches into sub-topics for registry configuration, access, and operations.

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Detailed commands would be found in the child pages covering:
- Registry configuration
- Registry management
- Registry access and authentication

## Relationships
- **Image Streams**: The internal registry works closely with OpenShift image streams to manage container images.
- **Builds**: The registry stores images produced by OpenShift build processes.
- **Deployments**: Workloads pull images from the registry during pod creation.
- **Authentication/Authorization**: Registry access is governed by OpenShift RBAC and service accounts.
- **Operator Management**: The internal registry is managed by the **Image Registry Operator** (`configs.imageregistry.operator.openshift.io`).

## Exam-Relevant Points
- OpenShift Container Platform ships with an **integrated container image registry** that is operator-managed.
- Understanding the difference between the **internal registry** and **external registries** (e.g., Red Hat registry, Quay, third-party) is fundamental.
- The internal registry is a key component for the build-deploy workflow within the cluster.
- Registry configuration is a distinct administrative domain tested on OpenShift certification exams (EX280/EX380).

