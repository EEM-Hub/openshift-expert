---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/registry
source: sources/en-documentation-openshift_container_platform-421-html-registry.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:55

## Overview
This is the top-level landing page for the OpenShift Container Platform 4.21 Registry documentation. It covers configuring and managing the internal (integrated) container image registry in OpenShift, as well as providing a general overview of registries associated with the platform.

## Key Concepts
- OpenShift Container Platform includes an **internal (integrated) container image registry** that can be configured and managed by cluster administrators
- The registry documentation covers both the **internal registry** and **external registries** associated with OpenShift
- The integrated registry provides image storage tightly coupled with the cluster, enabling automatic image builds, deployments, and access control via OpenShift's RBAC

## Commands and Syntax
- No specific commands or configuration syntax are provided on this landing page — detailed content resides in sub-pages covering registry configuration, access, and management

## Relationships
- **Image Streams**: The internal registry works closely with OpenShift image streams, which provide an abstraction layer over container images
- **Builds**: The registry stores images produced by OpenShift build processes (S2I, Docker, custom builds)
- **Deployments**: Deployment configurations and workloads pull images from the integrated registry
- **Authentication/RBAC**: Access to the registry is controlled through OpenShift's role-based access control
- **Storage**: The registry requires persistent storage configuration (e.g., PVCs, object storage like S3)
- **Cluster Operators**: The `image-registry` cluster operator manages the internal registry lifecycle

## Exam-Relevant Points
- OpenShift includes a **built-in internal container image registry** — know that it exists and is managed as a cluster operator
- The internal registry is configurable and can be enabled, disabled, or pointed at different storage backends
- Understanding the distinction between the **internal registry** (cluster-integrated) and **external registries** (e.g., Red Hat registry, Quay, Docker Hub) is important
- Registry configuration is a core cluster administration task in OpenShift 4.x

