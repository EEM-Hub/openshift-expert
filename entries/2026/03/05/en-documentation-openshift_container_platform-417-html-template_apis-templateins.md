---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/template_apis/templateinstance-template-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-template_apis-templateins.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:09



## Overview

The TemplateInstance resource (`template.openshift.io/v1`) requests and records the instantiation of a Template in OpenShift. It is a namespaced resource that tracks what was created from a template, including the requester's identity, the template spec with parameters, and the status of created objects. It is part of an experimental API but carries Compatibility Level 1 (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **TemplateInstance** records a specific instantiation of a Template — it ties together the template definition, parameters, and the resulting objects
- **`.spec.template`** contains the full Template definition including `objects` (required) and `parameters` (optional)
- **`.spec.secret`** references a Secret containing template parameter values, keeping sensitive values out of the TemplateInstance spec itself
- **`.spec.requester`** captures the identity (username, UID, groups, extra) of the agent that requested instantiation
- **Parameter substitution** uses `${PARAMETER_NAME}` syntax in template objects; the `generate` field supports random string generation using the `"expression"` generator
- **Expression generator** accepts simple regex-like patterns: `[a-zA-Z0-9]` for character ranges and `{length}` for repetition (e.g., `"[a-zA-Z0-9]{8}"` → `"hW4yQU5i"`)
- **Namespace handling**: hardcoded namespace values in objects are removed during instantiation, but namespaces containing `${PARAMETER_REFERENCE}` are preserved after substitution
- **Status conditions** have two types: `Ready` and `InstantiateFailure`, with required fields: `type`, `status`, `lastTransitionTime`, `reason`, `message`
- **`.status.objects[]`** tracks references to all objects created by the instantiation

## Commands and Syntax

API group: `template.openshift.io/v1`

**Key API endpoints:**
```
# List all TemplateInstances (cluster-wide)
GET /apis/template.openshift.io/v1/templateinstances

# CRUD within a namespace
POST   /apis/template.openshift.io/v1/namespaces/{namespace}/templateinstances
GET    /apis/template.openshift.io/v1/namespaces/{namespace}/templateinstances
DELETE /apis/template.openshift.io/v1/namespaces/{namespace}/templateinstances

# Single instance operations
GET    /apis/template.openshift.io/v1/namespaces/{namespace}/templateinstances/{name}
PUT    /apis/template.openshift.io/v1/namespaces/{namespace}/templateinstances/{name}
PATCH  /apis/template.openshift.io/v1/namespaces/{namespace}/templateinstances/{name}
DELETE /apis/template.openshift.io/v1/namespaces/{namespace}/templateinstances/{name}

# Status subresource
GET    /.../{name}/status
PUT    /.../{name}/status
PATCH  /.../{name}/status
```

**Parameter generation examples:**
| `from` pattern | Example output |
|---|---|
| `"test[0-9]{1}x"` | `"test7x"` |
| `"[0-1]{8}"` | `"01001100"` |
| `"0x[A-F0-9]{4}"` | `"0xB3AF"` |
| `"[a-zA-Z0-9]{8}"` | `"hW4yQU5i"` |

## Relationships

- **Template** → TemplateInstance records the instantiation of a Template; the full template spec is embedded in `.spec.template`
- **Secret** → referenced via `.spec.secret` to supply parameter values securely
- **Created objects** → tracked in `.status.objects[]` via `ObjectReference`
- **RBAC/Authentication** → `.spec.requester` captures the authenticated user identity
- Related to the broader **Template APIs** group (`BrokerTemplateInstance`, `Template`, `TemplateInstance`)

## Exam-Relevant Points

- TemplateInstance is the **record of a template being instantiated** — it is not the template itself
- The only supported parameter generator is `"expression"` — know the syntax for `from` patterns
- Parameter references use `${PARAMETER_NAME}` syntax
- Hardcoded namespaces in template objects are **stripped** during instantiation; parameterized namespaces are **preserved**
- Template parameters can be marked `required: true` — defaults to `false`
- If `value` is specified on a parameter, the generator is **ignored**
- The `secret` field provides a secure way to pass parameter values without embedding them in the TemplateInstance
- Status condition types are `Ready` and `InstantiateFailure`
- The `/watch` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `fieldValidation` supports three modes: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict`

