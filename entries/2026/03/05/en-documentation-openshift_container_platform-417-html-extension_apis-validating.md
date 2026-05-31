---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extension_apis/validatingwebhookconfiguration-admissionregistration-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-extension_apis-validating.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:13



## Overview

ValidatingWebhookConfiguration is a Kubernetes resource (API group `admissionregistration.k8s.io/v1`) used in OpenShift 4.17 to configure admission webhooks that can **accept or reject** objects during API requests **without modifying them**. It defines which resources/operations trigger the webhook, how to connect to the webhook service, and what failure behavior to apply.

## Key Concepts

- **Validating vs. Mutating**: ValidatingWebhookConfiguration only accepts or rejects requests — it does **not** modify objects (unlike MutatingWebhookConfiguration).
- **Required fields** per webhook entry: `name`, `clientConfig`, `sideEffects`, `admissionReviewVersions`.
- **failurePolicy**: Controls behavior when the webhook is unreachable — `Fail` (default, reject the request) or `Ignore` (skip the webhook).
- **sideEffects**: Must declare side effect behavior — `None`, `NoneOnDryRun`, `Some`, or `Unknown`. Dry-run requests are auto-rejected if sideEffects is `Some` or `Unknown`.
- **matchPolicy**: `Exact` (only match the exact API group/version specified) or `Equivalent` (default — match equivalent resources across API groups/versions, converting as needed).
- **namespaceSelector**: Label selector to filter which namespaces trigger the webhook. Empty selector matches everything.
- **objectSelector**: Label selector on the object itself. Opt-in mechanism — users can skip the webhook by not labeling objects.
- **matchConditions**: CEL expressions (max 64) for fine-grained filtering after rules/selectors. If ANY is FALSE, webhook is skipped; if ALL are TRUE, webhook is called.
- **timeoutSeconds**: 1–30 seconds, defaults to 10. After timeout, failurePolicy applies.
- **Self-protection**: Validating/Mutating webhook configurations are **never** called on admission requests for their own kind, preventing unrecoverable cluster states.
- **clientConfig**: Specifies webhook endpoint via either a `url` (must be HTTPS) or a `service` reference (in-cluster). CA bundle can be provided for TLS verification.

## Commands and Syntax

**API Endpoints:**
- `GET/POST/DELETE /apis/admissionregistration.k8s.io/v1/validatingwebhookconfigurations` — list, create, bulk delete
- `GET/PUT/PATCH/DELETE /apis/admissionregistration.k8s.io/v1/validatingwebhookconfigurations/{name}` — CRUD on specific config

**Rules structure (RuleWithOperations):**
- `apiGroups`: e.g. `["apps"]`, `["*"]` for all
- `apiVersions`: e.g. `["v1"]`, `["*"]` for all
- `operations`: `CREATE`, `UPDATE`, `DELETE`, `CONNECT`, or `*`
- `resources`: e.g. `["pods"]`, `["pods/log"]`, `["*/*"]`
- `scope`: `Cluster`, `Namespaced`, or `*` (default)

**Service reference fields:** `name` (required), `namespace` (required), `path` (optional), `port` (default 443)

**matchCondition CEL variables:** `object`, `oldObject`, `request`, `authorizer`, `authorizer.requestResource`

## Relationships

- **MutatingWebhookConfiguration**: Sibling resource that can modify objects; validating webhooks run after mutating webhooks in the admission chain.
- **Admission Controllers**: Part of the Kubernetes dynamic admission control pipeline.
- **CEL (Common Expression Language)**: Used in matchConditions for filtering.
- **Services / TLS**: Webhook endpoints require HTTPS; clientConfig ties into Kubernetes Services and CA trust.
- **LabelSelectors**: namespaceSelector and objectSelector reuse standard Kubernetes label selector mechanics.

## Exam-Relevant Points

- ValidatingWebhookConfiguration **cannot modify** objects — it only accepts or rejects.
- Default failurePolicy is **Fail** — webhook errors block the request.
- Default matchPolicy is **Equivalent** — requests are converted to match.
- Default timeout is **10 seconds** (range: 1–30).
- Webhooks are **never invoked on their own resource type** (self-protection).
- `sideEffects` is **required** — must be one of `None`, `NoneOnDryRun`, `Some`, `Unknown`.
- `admissionReviewVersions` is **required** — ordered list; validation fails if API server supports none of the listed versions.
- Service port defaults to **443**.
- matchConditions use **CEL expressions** and are limited to **64** per webhook.
- The `url` field must use **HTTPS** and should not reference in-cluster services (use `service` field instead).

