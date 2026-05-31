---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consolenotification-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consolenotif.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:57



## Overview
The ConsoleNotification custom resource (`console.openshift.io/v1`) allows administrators to configure banner notifications displayed in the OpenShift web console. It is a cluster-scoped resource that supports customizable text, colors, links, and placement locations within the console UI. Compatibility level 2: stable within a major release for a minimum of 9 months or 3 minor releases.

## Key Concepts
- **ConsoleNotification** is a cluster-scoped CR (no namespace) used to display banners/notifications in the OpenShift web console
- The only required field in the spec is `text` — the visible notification message
- **Location options**: `BannerTop`, `BannerBottom`, `BannerTopBottom` — controls where the banner appears in the console
- **Styling**: `backgroundColor` and `color` accept CSS color values for customizing the notification appearance
- **Link**: Optional object with required `href` (must be HTTPS) and `text` fields to add a clickable link to the notification
- Cluster-scoped resource — no namespace required, affects all console users

## Commands and Syntax
```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleNotification
metadata:
  name: example-notification
spec:
  text: "Cluster maintenance scheduled for Saturday"
  location: BannerTop
  backgroundColor: "#0066cc"
  color: "#fff"
  link:
    href: "https://example.com/maintenance-details"
    text: "View Details"
```

**API Endpoints:**
- `GET/POST/DELETE /apis/console.openshift.io/v1/consolenotifications` — list, create, delete collection
- `GET/PUT/PATCH/DELETE /apis/console.openshift.io/v1/consolenotifications/{name}` — CRUD on individual notifications
- `GET/PUT/PATCH /apis/console.openshift.io/v1/consolenotifications/{name}/status` — status subresource

## Relationships
- Part of the **Console APIs** group (`console.openshift.io/v1`), alongside other console customization CRs like ConsoleLink, ConsoleExternalLogLink, and ConsoleCLIDownload
- Related to **web console customization** — administrators use these to communicate cluster-wide information to all console users
- Supports `dryRun` and `fieldValidation` parameters consistent with standard Kubernetes API conventions

## Exam-Relevant Points
- The `spec.text` field is the **only required field** in the spec
- Valid `location` values are exactly three: **BannerTop**, **BannerBottom**, **BannerTopBottom**
- The `link.href` must be an **absolute secure URL (HTTPS)**
- ConsoleNotification is **cluster-scoped** (not namespaced)
- API group is `console.openshift.io/v1`
- This is a common way to display maintenance notices or important information to all cluster users via the web console

