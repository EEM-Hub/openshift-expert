---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extension_apis/mutatingwebhookconfiguration-admissionregistration-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-extension_apis-mutatingwe.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:13

## Overview

MutatingWebhookConfiguration is a Kubernetes resource (API group `admissionregistration.k8s.io/v1`) that defines admission webhooks capable of intercepting API requests and **modifying** (mutating) objects before they are persisted. It is a cluster-scoped resource used to register one or more mutating webhooks with the API server.

## Key Concepts

- **MutatingWebhookConfiguration** describes webhooks that can **accept, reject, or modify** incoming objects — unlike ValidatingWebhookConfiguration which can only accept or reject.
- Each webhook entry requires four fields: `name`, `clientConfig`, `sideEffects`, and `admissionReviewVersions`.
- **failurePolicy** controls behavior when the webhook is unreachable: `Fail` (default) rejects the request; `Ignore` allows it through.
- **matchPolicy** determines API version matching: `Equivalent` (default) converts requests across API group versions; `Exact` requires an exact match.
- **sideEffects** must be declared — acceptable values are `None` and `NoneOnDryRun` (v1). Webhooks with side effects must implement reconciliation since requests may be rejected later in the admission chain.
- **reinvocationPolicy**: `Never` (default) calls the webhook once; `IfNeeded` re-calls it if other admission plugins mutate the object afterward — webhooks using `IfNeeded` **must be idempotent**.
- **matchConditions** use CEL expressions to filter which matched requests actually invoke the webhook (max 64 conditions). CEL variables available: `object`, `oldObject`, `request`, `authorizer`.
- **namespaceSelector** and **objectSelector** use label selectors to scope which namespaces/objects trigger the webhook.
- **timeoutSeconds** defaults to 10, must be 1–30 seconds.
- **Safety guardrail**: Mutating/Validating webhook configurations are **never called on admission requests for their own kind** to prevent unrecoverable cluster states.
- **clientConfig** specifies the webhook endpoint via either a `url` (must be HTTPS) or a `service` reference (preferred for in-cluster webhooks). An optional `caBundle` provides a PEM-encoded CA for TLS validation.

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET/POST/DELETE  /apis/admissionregistration.k8s.io/v1/mutatingwebhookconfigurations

# Single resource operations
GET/PUT/PATCH/DELETE  /apis/admissionregistration.k8s.io/v1/mutatingwebhookconfigurations/{name}

# Watch (deprecated — use ?watch=true on list instead)
GET  /apis/admissionregistration.k8s.io/v1/watch/mutatingwebhookconfigurations
GET  /apis/admissionregistration.k8s.io/v1/watch/mutatingwebhookconfigurations/{name}
```

**Rule structure (`.webhooks[].rules[]`):**
```yaml
rules:
- apiGroups: ["apps"]
  apiVersions: ["v1"]
  operations: ["CREATE", "UPDATE"]  # CREATE, UPDATE, DELETE, CONNECT, or *
  resources: ["deployments"]        # e.g. "pods", "pods/log", "*/scale", "*/*"
  scope: "Namespaced"               # Cluster, Namespaced, or * (default)
```

**Query parameters for mutating operations:** `dryRun` (value: `All`) and `fieldValidation` (`Ignore`, `Warn` [default v1.23+], `Strict`).

## Relationships

- **ValidatingWebhookConfiguration** — the read-only counterpart; validates but cannot mutate objects.
- **Admission Controllers** — mutating webhooks are part of the broader admission control pipeline (mutating runs before validating).
- **CEL (Common Expression Language)** — used in `matchConditions` for fine-grained request filtering.
- **TLS / Certificates** — webhooks require HTTPS; `caBundle` or system trust roots validate the connection.
- **Services** — in-cluster webhooks reference a Kubernetes Service via `clientConfig.service`.
- **Dynamic Admission Control** — this is the mechanism for extending admission without recompiling the API server.

## Exam-Relevant Points

- Mutating webhooks can **modify** objects; validating webhooks cannot. Mutating webhooks run **before** validating webhooks.
- The `failurePolicy` default is **Fail** — an unreachable webhook will block requests by default.
- `sideEffects` is **required** and must be `None` or `NoneOnDryRun` for v1 webhooks.
- Timeout range is **1–30 seconds**, default **10 seconds**.
- Webhooks are **never invoked on their own MutatingWebhookConfiguration or ValidatingWebhookConfiguration** resources (cluster safety).
- `reinvocationPolicy: IfNeeded` requires **idempotent** webhook logic.
- `matchPolicy` defaults to **Equivalent**, meaning requests via alternative API versions are converted and still matched.
- The `scope` field in rules defaults to `*` (all scopes).
- The webhook `name` should be fully qualified (e.g., `imagepolicy.kubernetes.io`).
- `objectSelector` is opt-in only — end users can bypass it by not setting matching labels.

