---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis
source: sources/en-documentation-openshift_container_platform-417-html-console_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:59

## Overview
This is the landing page for the Console APIs reference guide in OpenShift Container Platform 4.17. It serves as an index for the console API objects and their detailed specifications. The actual API object details are found in sub-pages; this page itself contains minimal technical content.

## Key Concepts
- **Console APIs** are a category of API objects in OpenShift Container Platform that relate to the web console functionality
- These are OpenShift-specific APIs (not upstream Kubernetes), belonging to the `console.openshift.io` API group
- Console API objects allow customization and extension of the OpenShift web console
- Common Console API resources include:
  - `ConsoleCLIDownload` — adds CLI download links to the console
  - `ConsoleExternalLogLink` — adds log links pointing to external log aggregators
  - `ConsoleLink` — adds custom links to the console UI
  - `ConsoleNotification` — displays banner notifications in the console
  - `ConsolePlugin` — registers dynamic plugins that extend console functionality
  - `ConsoleQuickStart` — defines guided tutorials in the console
  - `ConsoleYAMLSample` — provides YAML samples in the console editor

## Commands and Syntax
No commands or configuration syntax are provided on this index page. Individual Console API object pages would contain spec details and example manifests.

## Relationships
- **Web Console**: Console APIs directly control and extend the OpenShift web console experience
- **Operators**: Operators often create Console API objects (e.g., `ConsolePlugin`) to integrate their UI into the console
- **RBAC**: Access to Console API objects is governed by standard OpenShift RBAC
- **OLM (Operator Lifecycle Manager)**: Operator bundles can declare `ConsolePlugin` resources to register UI extensions

## Exam-Relevant Points
- Console APIs are OpenShift-specific extensions (not part of upstream Kubernetes)
- `ConsolePlugin` is the primary mechanism for extending the web console with dynamic plugins (introduced in OCP 4.10+, GA in 4.12+)
- `ConsoleLink` and `ConsoleNotification` are commonly used for customizing the console for end users
- These are cluster-scoped or namespace-scoped custom resources managed via the standard `oc` CLI or API

