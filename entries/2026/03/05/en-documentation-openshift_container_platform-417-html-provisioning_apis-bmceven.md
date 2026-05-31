---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/bmceventsubscription-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-bmceven.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:29



## Overview
The BMCEventSubscription resource (API group `metal3.io/v1alpha1`) provides a "fast eventing" mechanism for bare metal hosts in OpenShift. It allows users to subscribe to BMC (Baseboard Management Controller) events by configuring a webhook destination, linking the subscription to a specific BareMetalHost, and optionally passing custom HTTP headers via a referenced Secret.

## Key Concepts
- **BMCEventSubscription** is a namespaced custom resource from the Metal3 project (`metal3.io/v1alpha1`)
- It implements an event subscription model: BMC hardware events are forwarded to a user-specified webhook URL
- **spec.destination** — the webhook URL where BMC events are sent
- **spec.hostName** — references a `BareMetalHost` resource whose BMC events you want to subscribe to
- **spec.context** — arbitrary user-provided string for tagging/filtering events
- **spec.httpHeadersRef** — references a Kubernetes Secret (by name/namespace) containing custom HTTP headers to include in webhook requests (e.g., for authentication)
- **status.subscriptionID** — the ID assigned to the active subscription
- **status.error** — captures any error from the subscription process

## Commands and Syntax
**API base path:** `/apis/metal3.io/v1alpha1/`

| Operation | Method | Endpoint |
|-----------|--------|----------|
| List all (cluster-wide) | GET | `/apis/metal3.io/v1alpha1/bmceventsubscriptions` |
| List in namespace | GET | `.../namespaces/{namespace}/bmceventsubscriptions` |
| Create | POST | `.../namespaces/{namespace}/bmceventsubscriptions` |
| Get specific | GET | `.../namespaces/{namespace}/bmceventsubscriptions/{name}` |
| Update (full) | PUT | `.../namespaces/{namespace}/bmceventsubscriptions/{name}` |
| Patch | PATCH | `.../namespaces/{namespace}/bmceventsubscriptions/{name}` |
| Delete specific | DELETE | `.../namespaces/{namespace}/bmceventsubscriptions/{name}` |
| Delete collection | DELETE | `.../namespaces/{namespace}/bmceventsubscriptions` |
| Read/update status | GET/PUT/PATCH | `.../bmceventsubscriptions/{name}/status` |

**Query parameters for write operations:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (reject unknown/duplicate fields)

## Relationships
- **BareMetalHost** — `spec.hostName` references a BareMetalHost; the subscription is meaningless without one
- **Secrets** — `spec.httpHeadersRef` points to a Secret containing HTTP headers for authenticated webhook delivery
- **Metal3 / Bare Metal Provisioning** — part of the Metal3 bare-metal management stack integrated into OpenShift's provisioning infrastructure
- **Ironic** — BMC event subscriptions ultimately interact with the Ironic bare-metal provisioning service that manages BMC communication

## Exam-Relevant Points
- The API group is `metal3.io/v1alpha1` — not a core Kubernetes API
- BMCEventSubscription is a **namespaced** resource
- The resource connects bare metal hardware event monitoring to webhook-based notification
- Custom HTTP headers for webhook authentication are stored in a **Secret**, not inline in the spec
- The status subresource has its own dedicated API endpoints (separate from the main resource endpoints)
- `fieldValidation` values: Ignore, Warn, Strict — know the behavioral differences

