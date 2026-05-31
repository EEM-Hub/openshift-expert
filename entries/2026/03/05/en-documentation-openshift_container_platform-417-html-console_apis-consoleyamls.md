---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consoleyamlsample-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consoleyamls.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:59



## Overview
ConsoleYAMLSample is a `console.openshift.io/v1` custom resource that allows administrators to customize the YAML samples shown in the OpenShift web console. These samples appear in a sidebar when users create resources, providing pre-built YAML templates or snippets that can be inserted into the editor. It has Compatibility Level 2 (stable within a major release for at least 9 months or 3 minor releases).

## Key Concepts
- **ConsoleYAMLSample** is a cluster-scoped resource (no namespace in the API path) for adding custom YAML examples to the web console's resource creation workflow.
- The `spec` has four required fields: `description`, `targetResource`, `title`, and `yaml`.
- **snippet mode** (`spec.snippet: true`): indicates the YAML is a fragment to insert at the user's cursor, not a complete resource definition.
- **targetResource**: specifies the `apiVersion` and `kind` of the resource the sample represents, controlling which resource creation form displays it.
- Compatibility Level 2: stable within a major release for minimum 9 months or 3 minor releases.

## Commands and Syntax
```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleYAMLSample
metadata:
  name: example-yaml-sample
spec:
  title: "Example Deployment"
  description: "A sample Deployment manifest"
  targetResource:
    apiVersion: apps/v1
    kind: Deployment
  yaml: |
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: example
    spec:
      replicas: 1
      ...
  snippet: false   # optional; true = insert at cursor
```

**API Endpoints:**
- `GET /apis/console.openshift.io/v1/consoleyamlsamples` — list all
- `POST /apis/console.openshift.io/v1/consoleyamlsamples` — create
- `GET/PUT/PATCH/DELETE /apis/console.openshift.io/v1/consoleyamlsamples/{name}` — single resource operations
- Supports `dryRun` and `fieldValidation` query parameters on mutating operations.

## Relationships
- Part of the **Console API group** (`console.openshift.io/v1`) alongside ConsoleLink, ConsoleNotification, ConsolePlugin, ConsoleQuickStart, and other console customization resources.
- Works with the **OpenShift web console** — samples appear in the sidebar during resource creation.
- **targetResource** ties a sample to any Kubernetes or OpenShift resource kind (Deployments, Services, Routes, etc.).
- Related to **ConsoleQuickStart** (guided tutorials) and **ConsolePlugin** (console extensions) as part of the broader console customization framework.

## Exam-Relevant Points
- ConsoleYAMLSample is cluster-scoped (not namespaced).
- API group is `console.openshift.io/v1`.
- Required spec fields: `description`, `targetResource`, `title`, `yaml`.
- The `snippet` boolean field distinguishes between complete resource definitions and insertable fragments.
- Compatibility Level 2 means it is stable but may change across major releases.
- This resource customizes the **web console experience** without modifying console source code — an operator/admin-level customization.

