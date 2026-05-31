---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/extension_apis
source: sources/en-documentation-openshift_container_platform-421-html-extension_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:39

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Extension APIs reference guide. It serves as an index to the detailed specifications of extension API objects — custom API resources that extend the base Kubernetes API within OpenShift.

## Key Concepts
- **Extension APIs** are API objects specific to OpenShift Container Platform that go beyond the standard Kubernetes API surface.
- These are documented as a **reference guide**, meaning they describe object schemas, fields, and specifications rather than tutorials.
- Extension APIs are versioned alongside the platform (this covers OCP 4.21).
- The distinction between "Extension APIs" and core Kubernetes APIs is an important organizational concept in OpenShift documentation.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The actual API object specifications are in the child pages.

## Relationships
- **Kubernetes API**: Extension APIs build on top of / extend the base Kubernetes API with OpenShift-specific resources (e.g., `Route`, `DeploymentConfig`, `BuildConfig`, `ImageStream`, etc.).
- **Custom Resource Definitions (CRDs)**: Many extension APIs are implemented as CRDs managed by OpenShift operators.
- **Operators**: Extension APIs are typically managed by cluster operators or OLM-installed operators.
- Related documentation sections: Networking (Routes), Builds (BuildConfig), Images (ImageStream), Security (SecurityContextConstraints).

## Exam-Relevant Points
- Know that OpenShift extends the Kubernetes API with its own set of API objects (extension APIs).
- Be able to distinguish OpenShift-specific resources (Routes, BuildConfigs, ImageStreams, DeploymentConfigs, Projects) from standard Kubernetes resources (Ingress, Deployments, Namespaces).
- Understand that `oc api-resources` can list all available API resources including extensions.
- The extension API reference covers the **spec and status fields** of these custom objects — useful for writing YAML manifests.

