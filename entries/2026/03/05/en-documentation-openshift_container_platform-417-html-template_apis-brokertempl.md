---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/template_apis/brokertemplateinstance-template-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-template_apis-brokertempl.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:07



## Overview

BrokerTemplateInstance is a cluster-scoped resource in the `template.openshift.io/v1` API group that holds service broker-related state associated with a TemplateInstance. It is part of an **experimental API** and links the OpenShift Template Service Broker to instantiated templates. Compatibility level 1 (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **BrokerTemplateInstance** bridges the Template Service Broker and TemplateInstance objects, tracking broker-specific state
- It is a **cluster-scoped** resource (no namespace in the API path)
- Part of an **experimental API** — may change or be removed
- The `spec` field is required and contains:
  - `templateInstance` (required) — ObjectReference to a TemplateInstance in a namespace
  - `secret` (required) — ObjectReference to a Secret containing template parameters
  - `bindingIDs` — list of `binding_id` strings accumulated from successive bind calls to the template service broker

## Commands and Syntax

**API Group:** `template.openshift.io/v1`

**Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/template.openshift.io/v1/brokertemplateinstances` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/template.openshift.io/v1/brokertemplateinstances/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/template.openshift.io/v1/watch/brokertemplateinstances` | GET (deprecated — use `watch` parameter instead) |

**Common parameters:** `dryRun` (set to `All` for dry run), `fieldValidation` (`Ignore`, `Warn`, `Strict`)

## Relationships

- **TemplateInstance** — BrokerTemplateInstance references a TemplateInstance via `spec.templateInstance`
- **Secret** — references a Secret containing template parameters via `spec.secret`
- **Template Service Broker** — this resource is the state holder for broker operations; binding IDs from OSB API bind calls are tracked here
- **Template API group** — sibling to Template and TemplateInstance resources

## Exam-Relevant Points

- BrokerTemplateInstance is **experimental** — know that it may not be a long-term stable feature
- It is **cluster-scoped**, not namespace-scoped
- The Template Service Broker is a deprecated component in newer OCP versions; this resource exists to support the Open Service Broker API integration
- The `watch` endpoints are deprecated in favor of using the `watch` query parameter on list operations
- `fieldValidation` default changed from `Ignore` (pre-v1.23) to `Warn` (v1.23+)

