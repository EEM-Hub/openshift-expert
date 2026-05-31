---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/registry
source: sources/en-documentation-openshift_container_platform-417-html-registry.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:37

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Registry documentation section. It covers configuring and managing the internal (integrated) container image registry and provides a general overview of registries associated with OpenShift Container Platform.

## Key Concepts
- OpenShift Container Platform includes an **internal (integrated) container image registry** that can be configured and managed by cluster administrators.
- The registry section covers both the **internal registry** and general registry concepts relevant to OCP.
- The integrated registry runs as a workload within the cluster itself.

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page — those appear in the sub-pages (e.g., configuring the registry operator, exposing the registry, etc.).

## Relationships
- **Image Streams**: The internal registry is tightly coupled with image streams, which provide an abstraction layer for container images.
- **Registry Operator**: The internal registry is managed by the `configs.imageregistry.operator.openshift.io` custom resource and the Image Registry Operator.
- **Builds and Deployments**: The internal registry serves as the default push/pull target for builds (`BuildConfig`) and deployments within the cluster.
- **Authentication & Authorization**: Registry access is governed by the cluster's RBAC — users need appropriate roles to push/pull images.

## Exam-Relevant Points
- OpenShift Container Platform ships with an **integrated container image registry** managed by an Operator.
- The internal registry is a key component for the internal image lifecycle (build → push → deploy).
- Understanding the difference between the **internal registry**, **external registries**, and **registry configuration** (e.g., allowed/blocked registries) is important for certification.
- On cloud-backed installations, the registry uses cloud storage (S3, GCS, Azure Blob); on bare metal or vSphere, storage must be configured (e.g., PV with `ReadWriteMany` or `ReadWriteOnce` depending on replica count).

