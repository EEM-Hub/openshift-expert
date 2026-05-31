---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/console_apis/consoleexternalloglink-console-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-console_apis-consoleexter.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:56



## Overview

ConsoleExternalLogLink is a `console.openshift.io/v1` custom resource that allows administrators to add custom external log links to the OpenShift web console. These links appear on the **Logs tab of the pod details page** and can be templated with pod-specific variables to deep-link into external logging systems (e.g., Splunk, Elasticsearch, Datadog).

## Key Concepts

- **Cluster-scoped resource** — no namespace required; part of the Console API group (`console.openshift.io/v1`)
- **Compatibility level 2** — stable within a major release for a minimum of 9 months or 3 minor releases
- **Required fields**: `spec.hrefTemplate` and `spec.text`
- **hrefTemplate** must be an absolute HTTPS URL; variables use `${variableName}` syntax
- **Supported template variables**:
  - `${resourceName}` — pod name
  - `${resourceUID}` — pod UID
  - `${containerName}` — container name
  - `${resourceNamespace}` — pod namespace
  - `${resourceNamespaceUID}` — namespace UID
  - `${podLabels}` — JSON-encoded pod labels (e.g., `{"key1":"value1"}`)
- **namespaceFilter** — optional regex (JavaScript RegExp) to restrict the link to matching namespaces (e.g., `^openshift-`)
- **text** — the display label shown in the console UI

## Commands and Syntax

```yaml
apiVersion: console.openshift.io/v1
kind: ConsoleExternalLogLink
metadata:
  name: my-log-link
spec:
  text: "View in External Logger"
  hrefTemplate: "https://example.com/logs?resourceName=${resourceName}&containerName=${containerName}&resourceNamespace=${resourceNamespace}&podLabels=${podLabels}"
  namespaceFilter: "^openshift-"   # optional
```

**API endpoints:**
```
# Collection
GET/POST/DELETE  /apis/console.openshift.io/v1/consoleexternalloglinks

# Individual resource
GET/PUT/PATCH/DELETE  /apis/console.openshift.io/v1/consoleexternalloglinks/{name}

# Status subresource
GET/PUT/PATCH  /apis/console.openshift.io/v1/consoleexternalloglinks/{name}/status
```

## Relationships

- Part of the **Console Operator** extension model alongside `ConsoleLink`, `ConsoleNotification`, `ConsolePlugin`, etc.
- Integrates the OpenShift web console with **external log aggregation systems**
- Related to pod logging concepts — works at the pod/container level
- The `namespaceFilter` ties into namespace-based multi-tenancy patterns

## Exam-Relevant Points

- `hrefTemplate` **must use HTTPS** — HTTP URLs are not allowed
- Both `hrefTemplate` and `text` are **required** fields in the spec
- Links appear specifically on the **Logs tab of the pod details page** — not elsewhere in the console
- The `namespaceFilter` uses **JavaScript RegExp** syntax, not Go or POSIX regex
- This is a **cluster-scoped** resource (no namespace in the API path)
- Template variables are substituted from the **pod resource** being viewed

