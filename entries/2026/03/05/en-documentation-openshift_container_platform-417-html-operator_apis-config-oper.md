---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/config-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-config-oper.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:05



## Overview

The Config resource (`operator.openshift.io/v1`) defines the behavior of the OpenShift Config Operator, which is responsible for creating the initial configuration of other components on the cluster. It also handles installation, migration, and synchronization of cloud configurations for AWS and Azure cloud-based clusters. This is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **Config Operator role**: Bootstrap operator that creates initial configuration for other cluster components and manages cloud config sync (AWS/Azure).
- **API Group**: `operator.openshift.io/v1` — part of the OpenShift operator API surface, not upstream Kubernetes.
- **`spec` fields**:
  - `logLevel` — Controls operand logging: `Normal`, `Debug`, `Trace`, `TraceAll` (default: `Normal`).
  - `operatorLogLevel` — Controls the operator's own logging (same valid values).
  - `managementState` — Whether/how the operator manages the component.
  - `observedConfig` — Sparse config the controller observed from cluster state; lives in spec because it's an input to the operator.
  - `unsupportedConfigOverrides` — Overrides final computed config; **unsupported by Red Hat**, **blocks cluster upgrades**, must be removed before upgrading.
- **`status` fields**: Standard operator status pattern — `conditions`, `generations`, `observedGeneration`, `readyReplicas`, `version`.
- **OperatorCondition**: Standard condition fields (`type` required, plus `status`, `reason`, `message`, `lastTransitionTime`).
- **GenerationStatus**: Tracks generation per resource (`group`, `resource`, `namespace`, `name`, `lastGeneration`, `hash`) for forced-update decisions.

## Commands and Syntax

API endpoints:

```
# Collection operations
GET    /apis/operator.openshift.io/v1/configs          # list
POST   /apis/operator.openshift.io/v1/configs          # create
DELETE /apis/operator.openshift.io/v1/configs          # delete collection

# Named resource operations
GET    /apis/operator.openshift.io/v1/configs/{name}
PUT    /apis/operator.openshift.io/v1/configs/{name}
PATCH  /apis/operator.openshift.io/v1/configs/{name}
DELETE /apis/operator.openshift.io/v1/configs/{name}

# Status subresource
GET    /apis/operator.openshift.io/v1/configs/{name}/status
PUT    /apis/operator.openshift.io/v1/configs/{name}/status
PATCH  /apis/operator.openshift.io/v1/configs/{name}/status
```

Query parameters for mutating operations:
- `dryRun=All` — process all dry-run stages without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)

## Relationships

- **Other `operator.openshift.io/v1` resources**: Config follows the same spec/status pattern as other OpenShift operator CRDs (Authentication, Console, DNS, Etcd, IngressController, etc.).
- **Cloud providers**: Directly relevant to AWS and Azure cluster configurations — handles cloud config migration and synchronization.
- **Cluster upgrades**: `unsupportedConfigOverrides` creates a direct dependency — it must be cleared before upgrades proceed.
- **Cluster Operators**: The Config Operator is one of the cluster operators visible via `oc get clusteroperators`.

## Exam-Relevant Points

- The Config Operator handles **initial configuration of other components** — it's a bootstrap-level operator.
- `unsupportedConfigOverrides` **blocks cluster upgrades** and is not supported by Red Hat — know this as a troubleshooting point for stalled upgrades.
- Valid log levels across OpenShift operators: **Normal, Debug, Trace, TraceAll**.
- `managementState` controls whether an operator actively manages its component (common pattern: `Managed`, `Unmanaged`, `Removed`).
- `observedConfig` lives in `.spec` (not `.status`) because it serves as input to the operator's reconciliation logic.
- The Config Operator specifically handles cloud config for **AWS and Azure** (not all cloud providers).
- Compatibility Level 1 = stable for minimum 12 months or 3 minor releases.

