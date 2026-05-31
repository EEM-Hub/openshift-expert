---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/cluster_apis
source: sources/en-documentation-openshift_container_platform-421-html-cluster_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:37

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Cluster APIs reference guide. It serves as an index to the detailed specifications of all cluster API objects available in OCP. The page itself contains no substantive technical content — it is a navigation entry point to the individual API resource documentation.

## Key Concepts
- **Cluster APIs** are the Kubernetes and OpenShift custom resource definitions (CRDs) that define and control cluster-level objects
- OCP 4.21 exposes these APIs for declarative management of cluster state
- The reference covers both upstream Kubernetes API objects and OpenShift-specific extensions
- API objects have detailed specifications (fields, types, defaults, required vs optional)

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The individual API object pages would contain schema definitions, field specifications, and example manifests.

## Relationships
- **Kubernetes API fundamentals** — OCP cluster APIs extend the core Kubernetes API model
- **Custom Resource Definitions (CRDs)** — many OCP-specific APIs are implemented as CRDs
- **Operators** — cluster APIs are typically managed by OpenShift operators (e.g., cluster-version-operator, machine-api-operator)
- **`oc explain`** — the CLI command used to inspect API object schemas at runtime
- **RBAC** — access to cluster APIs is governed by role-based access control

## Exam-Relevant Points
- Know that OCP extends the Kubernetes API with custom resources for platform-specific functionality
- Understand the distinction between cluster-scoped and namespace-scoped API objects
- Be familiar with using `oc api-resources` and `oc explain <resource>` to discover and inspect available APIs
- Cluster API objects are versioned (e.g., v1, v1beta1) and follow Kubernetes API versioning conventions

