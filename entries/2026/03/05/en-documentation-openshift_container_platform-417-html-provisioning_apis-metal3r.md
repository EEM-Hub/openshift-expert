---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/metal3remediationtemplate-infrastructure-cluster-x-k8s-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-metal3r.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:31



## Overview

The Metal3RemediationTemplate is a Kubernetes custom resource in OpenShift (API group `infrastructure.cluster.x-k8s.io/v1beta1`) that defines a template for creating Metal3Remediation objects. It is part of the Metal³ (Metal Kubed) bare-metal provisioning infrastructure and specifies how unhealthy bare-metal hosts should be remediated (e.g., rebooted) when detected by health checks.

## Key Concepts

- **Metal3RemediationTemplate** is a namespaced resource of type `object` that serves as a blueprint for creating `Metal3Remediation` instances.
- The resource belongs to the **Cluster API infrastructure provider** for bare metal (`infrastructure.cluster.x-k8s.io/v1beta1`).
- The **spec** contains a `template` field (required), which itself contains a `spec` describing remediation behavior.
- **Remediation strategy** (`spec.template.spec.strategy`) controls:
  - `type` (string) — the type of remediation action to perform
  - `retryLimit` (integer) — maximum number of remediation retries
  - `timeout` (string) — time to wait between remediation retries
- **Status** fields track observed state:
  - `lastRemediated` — timestamp of the last remediation
  - `phase` — current phase (e.g., Pending, Running, Done)
  - `retryCount` — number of remediation attempts so far

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/infrastructure.cluster.x-k8s.io/v1beta1/metal3remediationtemplates` | GET (list all) |
| `.../namespaces/{namespace}/metal3remediationtemplates` | GET, POST, DELETE (collection) |
| `.../namespaces/{namespace}/metal3remediationtemplates/{name}` | GET, PUT, PATCH, DELETE |
| `.../namespaces/{namespace}/metal3remediationtemplates/{name}/status` | GET, PUT, PATCH |

**Common query parameters for write operations:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`)

## Relationships

- **Metal3Remediation** — the actual remediation instance created from this template
- **MachineHealthCheck** — references a Metal3RemediationTemplate to define what remediation action to take when a machine is unhealthy
- **BareMetalHost** — the underlying bare-metal host that gets remediated (e.g., power-cycled)
- **Cluster API (CAPI)** — Metal3RemediationTemplate is part of the Metal³ infrastructure provider for the Cluster API framework
- **Metal3Machine / Metal3Cluster** — sibling resources in the Metal³ provider ecosystem

## Exam-Relevant Points

- The API group is `infrastructure.cluster.x-k8s.io/v1beta1` — not `metal3.io`
- The strategy fields (`retryLimit`, `timeout`, `type`) control remediation behavior and are nested under `spec.template.spec.strategy`
- The resource is **namespaced** (not cluster-scoped)
- Status tracks `phase`, `retryCount`, and `lastRemediated` — useful for monitoring remediation progress
- `fieldValidation` defaults changed at Kubernetes v1.23: prior versions default to `Ignore`, v1.23+ defaults to `Warn`
- This template pattern (template containing a spec) follows the standard Cluster API template convention used across all CAPI providers

