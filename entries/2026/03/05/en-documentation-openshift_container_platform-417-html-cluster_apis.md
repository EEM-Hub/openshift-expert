---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cluster_apis
source: sources/en-documentation-openshift_container_platform-417-html-cluster_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:44

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Cluster APIs reference guide. It serves as an index to detailed specifications of all cluster API objects available in OCP. The page itself contains no substantive technical content—it is a navigation entry point to the full API reference documentation.

## Key Concepts
- **Cluster APIs** are the Kubernetes and OpenShift custom resource definitions (CRDs) that define and manage cluster-level objects in OpenShift Container Platform.
- The reference covers OCP 4.17 specifically, though versions from 3.0 through 4.21 are documented separately.
- Cluster API objects have detailed specifications (fields, types, required/optional status) documented in this reference.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The actual API object specs (kinds, apiVersions, spec/status fields) are in the linked sub-pages.

## Relationships
- **Kubernetes API machinery**: Cluster APIs extend the core Kubernetes API with OpenShift-specific custom resources (e.g., `ClusterVersion`, `Infrastructure`, `OAuth`, `Proxy`, `DNS`, `Network`, `Ingress`, `Image`, `Build`, `Project`, `Scheduler`, `FeatureGate`).
- **Operators**: Many cluster API objects are managed by cluster operators (e.g., the `ClusterVersion` object is managed by the Cluster Version Operator).
- **Installation and configuration**: Cluster-scoped API objects define global platform behavior and are central to install-time and day-2 configuration.
- **`oc explain`**: Cluster API specs can be explored interactively with `oc explain <resource>`.

## Exam-Relevant Points
- Understand that OpenShift extends the Kubernetes API with cluster-scoped custom resources that control platform-wide behavior.
- Know that Cluster API references are version-specific—API objects may differ between OCP releases.
- Be familiar with key cluster-level resources: `ClusterVersion`, `Infrastructure`, `OAuth`, `DNS`, `Network`, `Ingress`, `Proxy`, `Scheduler`, `FeatureGate`, `Image`, `Build`, `Project`.
- Know how to inspect API objects using `oc explain` and `oc get` for cluster-scoped resources.

