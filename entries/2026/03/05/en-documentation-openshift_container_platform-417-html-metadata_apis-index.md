---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:14

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Metadata APIs reference guide. It serves as an index to the detailed specifications of metadata API objects available in OpenShift. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- **Metadata APIs** are a category of API objects in OpenShift Container Platform that deal with metadata — data about other resources and cluster state.
- Metadata APIs are distinct from other API groups (e.g., workload APIs, security APIs, config APIs) in the OpenShift API taxonomy.
- The reference covers OCP 4.17 specifically, though metadata APIs exist across versions (4.1 through 4.21+).

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. Individual metadata API object pages would contain spec/status field definitions and example manifests.

## Relationships
- **API groups**: Metadata APIs sit alongside other API categories such as Workloads, Networking, Security, Config, and Operator APIs in the OCP API reference structure.
- **Typical metadata API objects** in Kubernetes/OpenShift include resources like `Event`, `Binding`, `ComponentStatus`, and OpenShift-specific metadata resources.
- Related to **RBAC and auditing** since metadata objects often describe or annotate cluster state.

## Exam-Relevant Points
- Know that OpenShift organizes its APIs into logical categories, with **Metadata APIs** being one distinct group.
- Understand that metadata API objects provide information *about* the cluster and its resources rather than defining workloads or configuration directly.
- Be aware that API documentation is version-specific — API objects and fields can change between OCP releases.

