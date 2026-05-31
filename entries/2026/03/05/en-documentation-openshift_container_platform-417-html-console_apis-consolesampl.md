---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consolesample-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consolesampl.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:58



## Overview
ConsoleSample is an OpenShift Console API resource (`console.openshift.io/v1`) that allows administrators to customize the OpenShift web console by adding sample applications. Samples appear in the console's sample catalog and can source applications from either Git repositories or container images, providing users with quick-start templates for deploying services.

## Key Concepts
- **ConsoleSample** is a cluster-scoped custom resource for adding sample applications to the OpenShift web console's sample catalog
- Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases
- Required fields: `metadata`, `spec` (with `abstract`, `description`, `source`, `title`)
- Two source types supported: `GitImport` (from a Git repo) and `ContainerImport` (from a container image)
- **abstract**: Short intro, max 100 characters, shown on the sample card tile
- **description**: Long-form content, max 4096 characters, rendered as Markdown
- **title**: Display name, max 50 characters
- **provider**: Optional, max 50 characters, displayed as "Provided by <provider>"
- **type**: Optional label (max 20 chars) shown as a badge, e.g., "Builder Image", "Devfile", "Serverless Function"
- **tags**: Optional string array for filtering in the catalog (e.g., "Java", "Quarkus")
- **icon**: Optional base64-encoded image (max 10 KB), displayed on white background, max surface 40x100px; supports SVG via `data:image/svg+xml;base64,`
- Default HTTP service port is **8080** unless overridden via `targetPort` (range 1–65535)
- Git sources support only public repositories on GitHub, GitLab, and Bitbucket (URL max 256 chars)
- Git sources support optional `contextDir` (must start with `/`, max 256 chars) and `revision` (branch/tag/SHA, max 256 chars)

## Commands and Syntax
**API Endpoints:**
- `GET /apis/console.openshift.io/v1/consolesamples` — list all ConsoleSamples
- `POST /apis/console.openshift.io/v1/consolesamples` — create a ConsoleSample
- `DELETE /apis/console.openshift.io/v1/consolesamples` — delete collection
- `GET /apis/console.openshift.io/v1/consolesamples/{name}` — read specific sample
- `PUT /apis/console.openshift.io/v1/consolesamples/{name}` — replace a sample
- `PATCH /apis/console.openshift.io/v1/consolesamples/{name}` — partial update
- `DELETE /apis/console.openshift.io/v1/consolesamples/{name}` — delete specific sample

**fieldValidation options** (POST/PUT/PATCH): `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict`

## Relationships
- Part of the **Console APIs** group (`console.openshift.io/v1`), alongside other console customization resources like ConsoleLink, ConsoleNotification, ConsolePlugin, etc.
- Relates to **Developer Console** workflow — samples appear in the Add/Samples catalog
- Sources connect to **BuildConfig/S2I** (for GitImport) and **Deployments/ImageStreams** (for ContainerImport)
- Service and Route resources are automatically created for deployed samples
- Tags and type fields integrate with the console's **catalog filtering** system

## Exam-Relevant Points
- ConsoleSample API group and version: `console.openshift.io/v1`
- Two source types: `GitImport` and `ContainerImport` — know the distinction
- Default exposed port is **8080**; overridable via `targetPort`
- Git imports limited to **public** repos on GitHub, GitLab, Bitbucket only
- Required spec fields: `abstract`, `description`, `source`, `title`
- This is a **cluster-scoped** resource (no namespace in API path)
- Compatibility level 1 = stable API guaranteed for 12 months or 3 minor releases

