---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis/olmconfig-operators-coreos-com-v1
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis-olmconfi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:18



## Overview

OLMConfig is a cluster-scoped custom resource (`operators.coreos.com/v1`) that configures the behavior of Operator Lifecycle Manager (OLM) in OpenShift Container Platform. It provides feature toggles and tuning parameters that control how OLM manages operators across the cluster.

## Key Concepts

- **OLMConfig** is a singleton resource — it configures OLM globally for the entire cluster
- **API Group/Version**: `operators.coreos.com/v1`
- **Required field**: `metadata`
- **Two configurable features** under `.spec.features`:
  - **`disableCopiedCSVs`** (boolean): Disables OLM's "Copied CSV" feature for cluster-scoped operators (those installed via an OperatorGroup targeting all namespaces). When re-enabled, OLM recreates the copied CSVs automatically.
  - **`packageServerSyncInterval`** (string, duration format): Controls how often packageserver pods check CatalogSource status. Accepts hours (`h`), minutes (`m`), and seconds (`s`) only (e.g., `"60m"`). Defaults to the packageserver's built-in value if not set.
- **Status** uses standard Kubernetes `metav1.Condition` array with required fields: `lastTransitionTime`, `message`, `reason`, `status`, `type`

## Commands and Syntax

API endpoints:

```
# List/create/delete collection
/apis/operators.coreos.com/v1/olmconfigs
  GET    - list OLMConfig objects
  POST   - create an OLMConfig
  DELETE - delete collection

# Individual resource CRUD
/apis/operators.coreos.com/v1/olmconfigs/{name}
  GET    - read
  PUT    - replace
  PATCH  - partial update
  DELETE - delete

# Status subresource
/apis/operators.coreos.com/v1/olmconfigs/{name}/status
  GET    - read status
  PUT    - replace status
  PATCH  - partial update status
```

Common query parameters for write operations: `dryRun` (value: `All`) and `fieldValidation` (`Ignore`, `Warn`, `Strict`).

## Relationships

- **OperatorGroup**: `disableCopiedCSVs` specifically affects operators installed in OperatorGroups that target all namespaces (cluster-scoped operators)
- **ClusterServiceVersion (CSV)**: Copied CSVs are projections of a CSV into every namespace; disabling them reduces resource usage in large clusters
- **CatalogSource**: `packageServerSyncInterval` controls how frequently the packageserver polls CatalogSources for updates
- **OLM / Operator Lifecycle Manager**: OLMConfig is the top-level configuration knob for OLM behavior

## Exam-Relevant Points

- **`disableCopiedCSVs`** is the key feature toggle — know that it only affects cluster-scoped operators (OperatorGroup targeting all namespaces), and that re-enabling it causes OLM to recreate copied CSVs
- **`packageServerSyncInterval`** only accepts `h`, `m`, `s` duration units — no days or milliseconds
- OLMConfig belongs to API group `operators.coreos.com/v1` (same group as OperatorGroup, not `packages.operators.coreos.com`)
- Standard Kubernetes condition fields are used in status (`lastTransitionTime`, `message`, `reason`, `status`, `type`)
- The `fieldValidation` parameter defaults differ by Kubernetes version: `Ignore` before v1.23, `Warn` in v1.23+

