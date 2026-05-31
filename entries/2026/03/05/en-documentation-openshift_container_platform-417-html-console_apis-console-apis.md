---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/console-apis
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-console-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:56

## Overview
The Console APIs page documents the custom resource definitions (CRDs) in the `console.openshift.io/v1` API group that allow administrators and developers to extend and customize the OpenShift Web Console. These resources cover CLI downloads, log links, navigation links, notifications, dynamic plugins, guided workflows, sample applications, and YAML samples.

## Key Concepts
- All Console API resources belong to the **`console.openshift.io/v1`** API group and are of type `object`
- **Compatibility Level 1** (stable 12 months or 3 minor releases): `ConsolePlugin`, `ConsoleSample` — these are the most stable
- **Compatibility Level 2** (stable 9 months or 3 minor releases): all other Console APIs — slightly shorter stability guarantee
- Eight CRDs are defined:
  - **ConsoleCLIDownload** — configure CLI download links in the web console
  - **ConsoleExternalLogLink** — customize external log links
  - **ConsoleLink** — add custom links to the web console navigation
  - **ConsoleNotification** — display banner notifications in the console
  - **ConsolePlugin** — dynamically load code from another in-cluster service to extend the console
  - **ConsoleQuickStart** — create guided walkthrough workflows
  - **ConsoleSample** — add sample applications to the console
  - **ConsoleYAMLSample** — add YAML resource samples

## Commands and Syntax
No specific commands shown on this index page. These are Kubernetes CRDs manageable via:
```bash
oc get consoleplugins
oc get consolelinks
oc get consolenotifications
oc get consolequickstarts
# etc.
```

## Relationships
- **Web Console**: all these CRDs customize the OpenShift web console experience
- **Operators**: operators commonly create `ConsolePlugin` resources to add UI panels for their managed services
- **Cluster Administration**: `ConsoleNotification` and `ConsoleLink` are commonly used by admins to communicate with cluster users
- **Developer Experience**: `ConsoleQuickStart`, `ConsoleSample`, and `ConsoleYAMLSample` enhance onboarding

## Exam-Relevant Points
- All Console APIs are in the **`console.openshift.io/v1`** group — know this API group name
- **ConsolePlugin** is the mechanism for dynamically extending the web console with custom code from an in-cluster service (Compatibility Level 1 — most stable)
- **ConsoleNotification** is used to display informational banners to all console users
- **ConsoleLink** adds custom links to the console (useful for integrating external tools)
- **ConsoleCLIDownload** is how the console provides CLI tool downloads (e.g., `oc`, `odo`)
- Understand the difference between Compatibility Level 1 (12 months) and Level 2 (9 months) — indicates API stability guarantees

