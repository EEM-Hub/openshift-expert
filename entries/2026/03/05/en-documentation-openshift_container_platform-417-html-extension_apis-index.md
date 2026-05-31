---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extension_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-extension_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:12

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Extension APIs reference guide. It serves as an index to the detailed specifications of extension API objects — custom resource definitions and API extensions beyond the core Kubernetes API that OpenShift adds.

## Key Concepts
- **Extension APIs** are API objects specific to OpenShift Container Platform, beyond what upstream Kubernetes provides
- These are documented as a **reference guide** — meaning detailed field-level specifications for each API object
- Extension APIs distinguish OpenShift from vanilla Kubernetes by adding platform-specific resources (e.g., Routes, BuildConfigs, DeploymentConfigs, ImageStreams, etc.)
- Available across multiple OCP versions (3.x through 4.17), indicating long-lived API surface

## Commands and Syntax
No commands or configuration syntax are present on this landing page. The actual API object specifications are in the child pages.

## Relationships
- **Kubernetes APIs**: Extension APIs build on top of core Kubernetes API machinery (CustomResourceDefinitions, API aggregation)
- **Operators**: Many extension APIs are managed by OpenShift operators (e.g., the OpenShift API Server operator)
- **`oc api-resources`**: Can be used to list all available API resources including extensions
- **`oc explain <resource>`**: Can be used to inspect extension API object schemas from the CLI

## Exam-Relevant Points
- Know that OpenShift extends the Kubernetes API with additional resource types (Routes, BuildConfigs, ImageStreams, Projects, etc.)
- Understand the distinction between core Kubernetes APIs and OpenShift extension APIs
- Be able to use `oc api-resources` and `oc explain` to discover and inspect available API objects
- Extension APIs are versioned and may differ across OCP versions

