---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/storagestate-migration-k8s-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-storagestate.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:02



## Overview
StorageState is a `migration.k8s.io/v1alpha1` API resource in OpenShift that tracks the storage version state of a specific Kubernetes resource. It is used internally by the storage version migration system to know which storage encoding versions have been used for persisted objects, enabling safe API server upgrades and downgrades.

## Key Concepts
- **StorageState** tracks which storage version(s) a given resource's persisted instances may be encoded in.
- **`currentStorageVersionHash`** — the hash of the version objects are currently converted to before being persisted (as reported in the API server's discovery document).
- **`lastHeartbeatTime`** — timestamp of when the migration controller last checked the storage version hash in the discovery document.
- **`persistedStorageVersionHashes`** — list of all storage version hashes that persisted instances might still be encoded in. `"Unknown"` is a valid/default value.
- It is **not safe** to upgrade or downgrade an API server binary that doesn't support all versions listed in `persistedStorageVersionHashes`, or if `"Unknown"` is present.
- Once storage version migration completes for a resource, `persistedStorageVersionHashes` is refined to only contain `currentStorageVersionHash`.
- The `.spec.resource` identifies the target resource by **group** and **resource** name.
- This is an **alpha-level API** (`v1alpha1`), meaning it is subject to change.

## Commands and Syntax
**API Endpoints:**
- `GET /apis/migration.k8s.io/v1alpha1/storagestates` — list all StorageState objects
- `POST /apis/migration.k8s.io/v1alpha1/storagestates` — create a StorageState
- `DELETE /apis/migration.k8s.io/v1alpha1/storagestates` — delete collection
- `GET/PUT/PATCH/DELETE /apis/migration.k8s.io/v1alpha1/storagestates/{name}` — CRUD on a specific StorageState
- `GET/PUT/PATCH /apis/migration.k8s.io/v1alpha1/storagestates/{name}/status` — status subresource

**Common parameters:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`)

## Relationships
- Part of the **storage version migration** framework (`migration.k8s.io` API group), which ensures objects stored in etcd are re-encoded when the preferred storage version changes during cluster upgrades.
- Related to **StorageVersionMigration** resources that trigger the actual migration of persisted objects.
- Relevant during **OpenShift/Kubernetes version upgrades** — the system must ensure all persisted objects are migrated to the current storage version before old versions can be safely removed.
- Connects to the **API server discovery document**, which advertises the current storage version for each resource.

## Exam-Relevant Points
- StorageState is in the `migration.k8s.io/v1alpha1` API group — an alpha API.
- The `persistedStorageVersionHashes` field determines upgrade/downgrade safety: all listed versions must be supported by the target API server binary.
- `"Unknown"` in `persistedStorageVersionHashes` means it is **not safe** to change API server versions.
- Storage version migration is an internal mechanism — administrators generally don't interact with it directly, but understanding it is important for safe cluster upgrades.
- The `currentStorageVersionHash` comes from the API server's discovery document, not from the StorageState spec.

