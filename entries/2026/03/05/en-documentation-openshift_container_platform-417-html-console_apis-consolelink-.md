---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consolelink-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consolelink-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:57



## Overview
ConsoleLink is an OpenShift custom resource (`console.openshift.io/v1`) that allows administrators to add custom links to the OpenShift web console. Links can be placed in four locations: the Application Menu, Help Menu, User Menu, or Namespace Dashboard. It is a cluster-scoped resource with Compatibility Level 2 (stable within a major release for 9 months or 3 minor releases).

## Key Concepts
- **ConsoleLink** is a cluster-scoped CR — not namespaced — used to customize the OpenShift web console with additional links
- The `spec` field is required; within it, `href`, `location`, and `text` are all required fields
- `href` must be an **absolute secure URL** (must use HTTPS)
- Four valid **location** values: `ApplicationMenu`, `HelpMenu`, `UserMenu`, `NamespaceDashboard`
- **applicationMenu** sub-object: specifies `section` (required — groups the link under a heading) and optional `imageURL` (icon, 24x24px, must be HTTPS or Data URI)
- **namespaceDashboard** sub-object: controls which namespaces show the link; if omitted, the link appears in **all namespaces**
- Namespace filtering supports both an explicit `namespaces` string array and a `namespaceSelector` using standard label matching (`matchLabels` and `matchExpressions` with operators `In`, `NotIn`, `Exists`, `DoesNotExist`)

## Commands and Syntax
```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleLink
metadata:
  name: my-custom-link
spec:
  href: "https://example.com"
  text: "Example Link"
  location: ApplicationMenu       # or HelpMenu, UserMenu, NamespaceDashboard
  applicationMenu:                 # only when location=ApplicationMenu
    section: "My Section"
    imageURL: "https://example.com/icon.png"
  namespaceDashboard:              # only when location=NamespaceDashboard
    namespaces:
      - my-namespace
    namespaceSelector:
      matchLabels:
        env: production
```

**API Endpoints:**
- `GET/POST/DELETE /apis/console.openshift.io/v1/consolelinks` — list, create, or delete collection
- `GET/PUT/PATCH/DELETE /apis/console.openshift.io/v1/consolelinks/{name}` — CRUD on a specific link
- `GET/PUT/PATCH /apis/console.openshift.io/v1/consolelinks/{name}/status` — status subresource

## Relationships
- Part of the **Console APIs** group (`console.openshift.io/v1`), alongside other console customization CRs like ConsoleNotification, ConsoleExternalLogLink, and ConsoleYAMLSample
- Uses standard Kubernetes **label selectors** (same pattern as Deployments, Services, etc.) for namespace filtering
- Related to the **OpenShift web console** operator, which watches these resources to render custom links
- Cluster-admin privileges are typically required to create ConsoleLinks since they are cluster-scoped

## Exam-Relevant Points
- ConsoleLink is **cluster-scoped** (no namespace in metadata), even when targeting specific namespace dashboards
- The four valid `location` values: **ApplicationMenu, HelpMenu, UserMenu, NamespaceDashboard**
- `href` **must use HTTPS** — HTTP links are not allowed
- When `location=NamespaceDashboard` and no `namespaceDashboard` filter is specified, the link appears in **all** namespaces
- `applicationMenu.section` is **required** when location is ApplicationMenu — it determines the menu grouping
- The `namespaceSelector` uses standard `matchLabels`/`matchExpressions` semantics (requirements are ANDed)
- Compatibility Level 2: stable for minimum 9 months or 3 minor releases within a major release

