---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/console_apis
source: sources/en-documentation-openshift_container_platform-421-html-console_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:38

## Overview
The Console APIs page is a top-level reference guide for OpenShift Container Platform 4.21 that describes the console API objects and their detailed specifications. This is an index/landing page for the Console APIs section, which covers the custom resource definitions used to extend and customize the OpenShift web console.

## Key Concepts
- **Console APIs** are a set of API objects specific to OpenShift (not upstream Kubernetes) that control the behavior and appearance of the OpenShift web console.
- These APIs fall under the `console.openshift.io` API group.
- Console API resources allow administrators and operators to extend the web console with custom links, notifications, downloads, CLI tools, and more — declaratively via CRDs.
- This is a **reference guide**, meaning it documents object schemas and fields rather than tutorials.

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. The detailed specs are in the sub-pages for individual console API objects such as:
- `ConsoleCLIDownload`
- `ConsoleExternalLogLink`
- `ConsoleLink`
- `ConsoleNotification`
- `ConsolePlugin`
- `ConsoleQuickStart`
- `ConsoleSample`
- `ConsoleYAMLSample`

## Relationships
- **Web Console**: These APIs directly control what appears in the OpenShift web console.
- **Operators**: Operators frequently use Console APIs (e.g., `ConsolePlugin`) to add UI extensions for their managed services.
- **Cluster Administration**: Console APIs like `ConsoleLink` and `ConsoleNotification` are used by cluster admins to customize the console experience for users.
- **API Groups**: Part of the `console.openshift.io/v1` API group, distinct from core Kubernetes APIs.

## Exam-Relevant Points
- Console APIs are **OpenShift-specific** extensions — they do not exist in upstream Kubernetes.
- The `ConsolePlugin` resource is the primary mechanism for extending the web console with dynamic plugins (important for OCP 4.12+).
- `ConsoleLink` can add links at different scopes: cluster-level, namespace-level, or application menu.
- `ConsoleNotification` allows cluster admins to display banner notifications to all console users.
- `ConsoleCLIDownload` exposes CLI tool download links in the console (e.g., for `oc`, `odo`, custom tools).
- These are declarative CRDs — no console restart is needed; changes are picked up dynamically.

