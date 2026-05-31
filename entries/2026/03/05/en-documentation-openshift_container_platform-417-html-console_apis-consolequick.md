---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consolequickstart-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consolequick.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:58



## Overview
ConsoleQuickStart is an OpenShift Console API resource (`console.openshift.io/v1`) that provides guided, step-by-step workflows within the OpenShift web console. It allows administrators to create interactive tutorials that walk users through tasks, with built-in review/validation steps. It has Compatibility Level 2 (stable within a major release for 9 months or 3 minor releases).

## Key Concepts
- **ConsoleQuickStart** is a cluster-scoped custom resource (no namespace in API path) that defines an interactive walkthrough in the web console
- **Compatibility Level 2**: Stable within a major release for a minimum of 9 months or 3 minor releases (whichever is longer)
- Required spec fields: `description`, `displayName`, `durationMinutes`, `introduction`, `tasks`
- **Tasks** are ordered steps; each task requires a `title` and `description` (supports markdown)
- **Task review**: Optional validation mechanism where users confirm task completion via Yes/No radio buttons; requires `failedTaskHelp` and `instructions`
- **Task summary**: Shows pass/fail message after review; requires `failed` and `success` strings
- **Access control**: `accessReviewResources` can restrict quick start visibility based on user RBAC — if any access review fails, the quick start is hidden
- **Icon**: Base64-encoded vector image, recommended size 40x40
- **nextQuickStart**: Links quick starts into learning paths by suggesting follow-up guides
- **prerequisites**: List of conditions (markdown) users must meet before starting
- **tags**: String labels for categorization/filtering
- Multiple fields support markdown: `description`, `introduction`, `conclusion`, `prerequisites`, task `description`, review `instructions`, review `failedTaskHelp`, summary `failed`

## Commands and Syntax
```bash
# List all quick starts
oc get consolequickstarts

# Get a specific quick start
oc get consolequickstart <name> -o yaml

# API endpoints
GET    /apis/console.openshift.io/v1/consolequickstarts
POST   /apis/console.openshift.io/v1/consolequickstarts
DELETE /apis/console.openshift.io/v1/consolequickstarts

GET    /apis/console.openshift.io/v1/consolequickstarts/{name}
PUT    /apis/console.openshift.io/v1/consolequickstarts/{name}
PATCH  /apis/console.openshift.io/v1/consolequickstarts/{name}
DELETE /apis/console.openshift.io/v1/consolequickstarts/{name}
```

API supports `dryRun` and `fieldValidation` parameters on mutating operations.

## Relationships
- Part of the **Console APIs** group (`console.openshift.io/v1`), alongside ConsoleLink, ConsoleNotification, ConsolePlugin, etc.
- Uses standard Kubernetes **ResourceAttributes** for access review (same structure as SubjectAccessReview)
- Quick starts can chain together via `nextQuickStart` to form learning sequences
- Integrates with OpenShift RBAC — visibility is gated by `accessReviewResources`
- Cluster-scoped resource (not namespaced)

## Exam-Relevant Points
- ConsoleQuickStart API group: `console.openshift.io/v1`
- It is a **cluster-scoped** resource (API path has no namespace segment)
- Required spec fields: `description`, `displayName`, `durationMinutes`, `introduction`, `tasks`
- Each task requires `title` and `description`; review requires `failedTaskHelp` and `instructions`
- `accessReviewResources` uses standard Kubernetes ResourceAttributes (group, resource, verb, namespace, etc.) to control visibility
- Compatibility Level 2 guarantees stability for 9 months or 3 minor releases within a major release
- Quick starts are hidden (not just disabled) when access reviews fail

