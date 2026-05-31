---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extension_apis
source: sources/en-documentation-openshift_container_platform-417-html-extension_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:14

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Extension APIs reference guide. It serves as an index to the detailed specifications of extension API objects — custom API resources that extend the base Kubernetes API within OpenShift. The page itself contains no substantive technical content beyond introducing the section.

## Key Concepts
- **Extension APIs** are API objects specific to OpenShift Container Platform that go beyond the standard Kubernetes API surface.
- These are documented as a **reference guide**, meaning they describe object schemas, fields, and specifications rather than workflows.
- Extension APIs distinguish OpenShift from upstream Kubernetes by providing platform-specific resources (e.g., `Route`, `BuildConfig`, `DeploymentConfig`, `ImageStream`, `Project`, etc.).
- Available across OCP versions from 3.0 through 4.17.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The child pages would contain the actual API object specifications (GVK — Group, Version, Kind), field definitions, and example manifests.

## Relationships
- **Kubernetes API**: Extension APIs build on top of the core Kubernetes API (pods, services, deployments, etc.) via Custom Resource Definitions (CRDs) and aggregated API servers.
- **Operators**: Many extension APIs are managed by Operators (e.g., the OpenShift API server, cluster-version operator).
- **`oc explain`**: Extension API objects can be explored using `oc explain <resource>` on a running cluster.
- **RBAC**: Access to extension APIs is governed by the same role-based access control system as core Kubernetes APIs.

## Exam-Relevant Points
- Know that OpenShift extends the Kubernetes API with its own resource types (Extension APIs).
- Understand the distinction between core Kubernetes APIs and OpenShift-specific extension APIs.
- Be able to identify key OpenShift-specific resources: `Route`, `BuildConfig`, `DeploymentConfig`, `ImageStream`, `Project`, `ClusterVersion`, `MachineSet`, etc.
- Know how to discover available API resources on a cluster: `oc api-resources`, `oc explain <resource>`.

