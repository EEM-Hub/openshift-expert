---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/kubestorageversionmigrator-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-kubestorage.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:12



## Overview

The KubeStorageVersionMigrator is an OpenShift operator API resource (`operator.openshift.io/v1`) that configures an operator to manage the kube-storage-version-migrator component. This component handles migrating stored Kubernetes resources to their latest storage version when API schemas change between cluster upgrades. It is a Compatibility Level 1 resource (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **Purpose**: Manages the kube-storage-version-migrator, which ensures stored resources in etcd are re-written to their current storage version after API changes (e.g., during upgrades)
- **API Group**: `operator.openshift.io/v1` — part of the OpenShift operator configuration API family
- **Object type**: Cluster-scoped (no namespace in API path), requires `spec` field
- **managementState**: Controls whether the operator actively manages the component (Managed, Unmanaged, Removed, Force)
- **logLevel / operatorLogLevel**: Two separate log level controls — one for the operand (the migrator itself), one for the operator managing it. Valid values: `Normal`, `Debug`, `Trace`, `TraceAll`
- **unsupportedConfigOverrides**: Overrides final computed configuration — **unsupported by Red Hat**, blocks cluster upgrades, must be removed before upgrading
- **observedConfig**: Sparse config the controller has observed from cluster state; lives in spec because it's an input to the operator's reconciliation
- **Status tracking**: Uses standard operator conditions, generation tracking, readyReplicas, and version fields

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET/POST/DELETE /apis/operator.openshift.io/v1/kubestorageversionmigrators

# Individual resource operations
GET/PUT/PATCH/DELETE /apis/operator.openshift.io/v1/kubestorageversionmigrators/{name}

# Status subresource
GET/PUT/PATCH /apis/operator.openshift.io/v1/kubestorageversionmigrators/{name}/status
```

**Query parameters for write operations:**
- `dryRun=All` — process all dry-run stages without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (fail on unknown/duplicate fields)

## Relationships

- **Operator framework pattern**: Follows the same spec/status structure as other OpenShift operator APIs (KubeAPIServer, OpenShiftAPIServer, etc.) under `operator.openshift.io/v1`
- **Storage version migration**: Relates to Kubernetes StorageVersionMigration resources — this operator manages the controller that processes those migrations
- **Cluster upgrades**: Critical during version upgrades when etcd-stored resources need re-encoding to new storage versions
- **Cluster Version Operator (CVO)**: The CVO manages this operator as part of the cluster's control plane operators

## Exam-Relevant Points

- KubeStorageVersionMigrator is a **cluster-scoped** operator resource under `operator.openshift.io/v1`
- The `unsupportedConfigOverrides` field **blocks cluster upgrades** and must be removed before upgrading
- Log levels for the operator and operand are configured **separately** (`operatorLogLevel` vs `logLevel`)
- Compatibility Level 1 means stable for **minimum 12 months or 3 minor releases**
- The status uses standard **OperatorCondition** types with `type` as a required field
- Generation tracking in status enables the operator to detect changes requiring reconciliation

