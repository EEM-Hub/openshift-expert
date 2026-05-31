---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consoleclidownload-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consoleclido.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:56



## Overview
The ConsoleCLIDownload resource (`console.openshift.io/v1`) is an OpenShift Console API extension that allows administrators to configure CLI tool download links exposed through the OpenShift web console. It is a cluster-scoped, stable API (Compatibility Level 2) that defines downloadable CLI binaries with display names, descriptions (supporting markdown), and HTTPS links.

## Key Concepts
- **ConsoleCLIDownload** is a custom resource in the `console.openshift.io/v1` API group used to register CLI tools for download via the web console
- **Compatibility Level 2**: Stable within a major release for a minimum of 9 months or 3 minor releases (whichever is longer)
- The resource is cluster-scoped (no namespace) — it appears at the cluster level
- Required fields: `spec.description`, `spec.displayName`, `spec.links`
- Each link requires an `href` (must be HTTPS) and optionally a `text` display label
- Descriptions support markdown formatting
- The `fieldValidation` parameter controls how unknown/duplicate fields are handled: `Ignore` (default pre-v1.23), `Warn` (default v1.23+), or `Strict`

## Commands and Syntax
**API Endpoints:**
```
# Collection operations
GET/POST/DELETE  /apis/console.openshift.io/v1/consoleclidownloads

# Individual resource operations
GET/PUT/PATCH/DELETE  /apis/console.openshift.io/v1/consoleclidownloads/{name}

# Status subresource
GET/PUT/PATCH  /apis/console.openshift.io/v1/consoleclidownloads/{name}/status
```

**Resource structure:**
```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleCLIDownload
metadata:
  name: my-cli-tool
spec:
  displayName: "My CLI Tool"
  description: "A custom CLI tool for cluster operations"
  links:
    - href: "https://example.com/downloads/my-cli-linux"
      text: "Download for Linux"
    - href: "https://example.com/downloads/my-cli-mac"
      text: "Download for macOS"
```

## Relationships
- Part of the **Console APIs** group (`console.openshift.io/v1`), alongside other console extensions like ConsoleLink, ConsoleNotification, ConsolePlugin
- Links appear in the OpenShift **web console** under the CLI downloads / command-line tools section
- Commonly used to expose downloads for `oc`, `odo`, `kubectl`, and custom operator CLIs
- Supports the `dryRun=All` parameter consistent with standard Kubernetes API conventions
- Has a `/status` subresource following standard Kubernetes patterns

## Exam-Relevant Points
- ConsoleCLIDownload is the mechanism for adding custom CLI download links to the OpenShift web console
- The API group is `console.openshift.io/v1` — not core Kubernetes
- Links **must** use HTTPS (`href` requires absolute secure URL)
- The three required spec fields are `description`, `displayName`, and `links`
- This is a cluster-scoped resource (no namespace in the API path)
- Compatibility Level 2 guarantees stability for 9 months or 3 minor releases within a major release

