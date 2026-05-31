---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/storageversionmigration-migration-k8s-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-storageversi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:02



## Overview

The StorageVersionMigration resource (`migration.k8s.io/v1alpha1`) is a Kubernetes API object in OpenShift Container Platform 4.17 that represents a migration of stored data to the latest storage version. It allows cluster administrators to trigger re-writing of existing objects in etcd so they are stored using the current storage schema version, which is important during API version upgrades.

## Key Concepts

- **StorageVersionMigration** is a cluster-scoped resource in the `migration.k8s.io/v1alpha1` API group
- It migrates stored data for a specified resource (group/version/resource) to the latest storage version
- The `.spec.resource` field is **immutable** once set — you cannot change which resource a migration targets after creation
- A `continueToken` in `.spec` tracks pagination progress through the list of objects being migrated
- Status is tracked via **conditions** array with standard fields: `type`, `status` (True/False/Unknown), `reason`, `message`, `lastUpdateTime`
- When conditions indicate the migration is "Running", the `continueToken` can be used to check progress

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/migration.k8s.io/v1alpha1/storageversionmigrations` | GET (list), POST (create), DELETE (delete collection) |
| `/apis/migration.k8s.io/v1alpha1/storageversionmigrations/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/migration.k8s.io/v1alpha1/storageversionmigrations/{name}/status` | GET, PUT, PATCH |

**Spec structure:**
```yaml
apiVersion: migration.k8s.io/v1alpha1
kind: StorageVersionMigration
metadata:
  name: <name>
spec:
  resource:
    group: ""        # API group name
    resource: ""     # resource type name
    version: ""      # API version name
```

**fieldValidation options** (for POST/PUT/PATCH): `Ignore` (default pre-v1.23), `Warn` (default v1.23+), `Strict`

## Relationships

- Related to **etcd storage** and how Kubernetes persists API objects
- Connected to **API version lifecycle** — when an API version is deprecated/removed, existing objects stored in the old version need migration
- Works alongside **StorageState** and **StorageVersionMigration controller** in the cluster
- Relevant to **cluster upgrades** where storage encoding versions change

## Exam-Relevant Points

- StorageVersionMigration is in the `migration.k8s.io/v1alpha1` API group (alpha-level API)
- The `.spec.resource` field is **immutable** after creation
- The resource target is specified by three fields: `group`, `resource`, and `version`
- Status conditions require `status` and `type` as mandatory fields
- The `continueToken` allows monitoring migration progress for large datasets
- `dryRun: All` is the only valid dry run directive value
- fieldValidation default changed from `Ignore` to `Warn` starting in Kubernetes v1.23

