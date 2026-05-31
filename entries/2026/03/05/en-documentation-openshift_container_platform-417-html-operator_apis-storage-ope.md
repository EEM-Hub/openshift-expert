---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/storage-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-storage-ope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:15



## Overview

The Storage operator API (`operator.openshift.io/v1`) provides a configuration interface for managing the cluster storage operator in OpenShift Container Platform. The canonical instance is named `cluster`. It is a Compatibility Level 1 resource, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **Storage CR**: A cluster-scoped custom resource of kind `Storage` in the `operator.openshift.io/v1` API group that configures the cluster storage operator.
- **Canonical name**: The singleton instance must be named `cluster`.
- **managementState**: Controls whether the operator actively manages its component (e.g., Managed, Unmanaged, Removed).
- **logLevel / operatorLogLevel**: Two separate log level controls — one for the operand (storage components) and one for the operator itself. Valid values: `Normal`, `Debug`, `Trace`, `TraceAll` (default: `Normal`).
- **vsphereStorageDriver**: Selects the storage driver on vSphere clusters. Once set to `CSIWithMigrationDriver`, it cannot be changed back. This field is **deprecated** and will be removed in a future release. Current default is `CSIWithMigrationDriver`.
- **unsupportedConfigOverrides**: Allows overriding computed operator configuration. **Not supported by Red Hat**, blocks cluster upgrades, and must be removed before upgrading.
- **observedConfig**: A sparse config the controller has observed from cluster state; lives in `.spec` because it serves as input to the operator's reconciliation level.
- **Status conditions**: Standard `OperatorCondition` array tracking the operator's health (fields: `type`, `status`, `reason`, `message`, `lastTransitionTime`).
- **Generations tracking**: `.status.generations[]` tracks generation per resource (group, resource, namespace, name, lastGeneration, hash) for reconciliation decisions.

## Commands and Syntax

**API Endpoints:**

```
# Collection operations
GET    /apis/operator.openshift.io/v1/storages          # List
POST   /apis/operator.openshift.io/v1/storages          # Create
DELETE /apis/operator.openshift.io/v1/storages          # Delete collection

# Individual resource
GET    /apis/operator.openshift.io/v1/storages/{name}   # Read
PUT    /apis/operator.openshift.io/v1/storages/{name}   # Replace
PATCH  /apis/operator.openshift.io/v1/storages/{name}   # Partial update
DELETE /apis/operator.openshift.io/v1/storages/{name}   # Delete

# Status subresource
GET    /apis/operator.openshift.io/v1/storages/{name}/status
PUT    /apis/operator.openshift.io/v1/storages/{name}/status
PATCH  /apis/operator.openshift.io/v1/storages/{name}/status
```

**Query parameters for write operations:**
- `dryRun=All` — process without persisting changes
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`

## Relationships

- **Cluster Storage Operator**: This CR is the configuration input for the cluster-storage-operator, which manages storage components (CSI drivers, default StorageClasses, etc.).
- **vSphere CSI Migration**: The `vsphereStorageDriver` field relates to the in-tree to CSI migration path for vSphere storage.
- **Operator Framework pattern**: Follows the same `.spec`/`.status` pattern as other `operator.openshift.io/v1` resources (e.g., Console, DNS, Network operators) with shared fields like `managementState`, `logLevel`, `observedConfig`.
- **Cluster upgrades**: Use of `unsupportedConfigOverrides` directly blocks upgrade paths.

## Exam-Relevant Points

- The Storage operator singleton must be named **`cluster`** — this is the canonical name.
- **`unsupportedConfigOverrides` blocks cluster upgrades** and must be removed before upgrading.
- `vsphereStorageDriver` set to `CSIWithMigrationDriver` is **irreversible** and is the current default; the field itself is deprecated.
- Two distinct log level fields exist: `logLevel` (for the operand) and `operatorLogLevel` (for the operator process itself).
- `managementState` controls whether the operator manages its components — know the difference between `Managed`, `Unmanaged`, and `Removed`.
- Compatibility Level 1 means this API is stable for at least 12 months or 3 minor releases within a major release.

