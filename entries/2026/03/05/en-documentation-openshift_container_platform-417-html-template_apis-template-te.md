---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/template_apis/template-template-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-template_apis-template-te.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:09



## Overview

The Template API (`template.openshift.io/v1`) is an OpenShift-specific resource that defines a parameterized set of Kubernetes/OpenShift objects that can be instantiated together. Templates enable repeatable deployment patterns by allowing users to define a collection of resources with variable substitution, random value generation, and instructional messages.

## Key Concepts

- **Template** contains inputs needed to produce a Config — a collection of fully-resolved Kubernetes objects
- Compatibility level 1: stable within a major release for minimum 12 months or 3 minor releases
- The only **required field** is `objects` — the array of resources to include
- **`objects`**: Array of `RawExtension` resources; hardcoded namespace values are removed during instantiation, but `${PARAMETER_REFERENCE}` namespace values are preserved
- **`parameters`**: Optional array defining name/value variables processed during Template-to-Config transformation
- **`labels`**: Optional set applied to every object during instantiation
- **`message`**: Optional instructional text displayed after instantiation; supports parameter substitution
- **Parameter fields**: `name` (required), `description`, `displayName`, `from`, `generate`, `value`, `required`
- **Generator**: The only supported generator type is `"expression"`, which produces random strings from simple regex-like patterns

## Commands and Syntax

**Parameter generation examples:**

| `from` pattern | Example output |
|---|---|
| `"test[0-9]{1}x"` | `"test7x"` |
| `"[0-1]{8}"` | `"01001100"` |
| `"0x[A-F0-9]{4}"` | `"0xB3AF"` |
| `"[a-zA-Z0-9]{8}"` | `"hW4yQU5i"` |

**Referencing parameters in objects:** `${PARAMETER_NAME}`

**Key API endpoints:**

| Endpoint | Methods |
|---|---|
| `/apis/template.openshift.io/v1/templates` | GET (list/watch) |
| `/apis/template.openshift.io/v1/namespaces/{namespace}/templates` | GET, POST, DELETE |
| `/apis/template.openshift.io/v1/namespaces/{namespace}/templates/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/template.openshift.io/v1/namespaces/{namespace}/processedtemplates` | POST (instantiate) |

**Processing a template** (instantiation): POST to the `processedtemplates` endpoint with the Template body.

## Relationships

- **Templates → Config**: Templates are transformed into Configs (sets of resolved resources)
- **Templates → Parameters**: Parameters drive variable substitution using `${NAME}` syntax
- **Templates → Any K8s/OCP resource**: The `objects` array can contain any resource type (Deployments, Services, Routes, etc.)
- Related to `TemplateInstance` and `BrokerTemplateInstance` resources in the same API group
- Templates are namespaced resources but can be listed across all namespaces
- Supports standard Kubernetes `dryRun` and `fieldValidation` query parameters

## Exam-Relevant Points

- The **only required field** in a Template is `objects`
- The **only supported generator** is `"expression"` — know the regex-like syntax for random string generation
- Hardcoded namespaces in objects are **removed** during instantiation; only `${PARAMETER_REFERENCE}` namespaces are respected
- Parameters are referenced using `${PARAMETER_NAME}` syntax (not `{{}}` or other formats)
- The `message` field supports parameter substitution for displaying generated credentials
- To **process/instantiate** a template via API, POST to the `processedtemplates` endpoint
- A parameter's `value` field takes precedence over the `generate`/`from` generator — if `value` is set, the generator is ignored
- The `required` field on parameters defaults to `false`

