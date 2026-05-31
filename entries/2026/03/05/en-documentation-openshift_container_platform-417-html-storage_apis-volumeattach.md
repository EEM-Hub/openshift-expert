---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage_apis/volumeattachment-storage-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-storage_apis-volumeattach.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:02



## Overview

The VolumeAttachment resource (`storage.k8s.io/v1`) captures the intent to attach or detach a specified volume to/from a specified node in OpenShift Container Platform. VolumeAttachment objects are non-namespaced and cluster-scoped, managed primarily by CSI drivers and the external-attacher component rather than by users directly.

## Key Concepts

- **VolumeAttachment** is a cluster-scoped (non-namespaced) Kubernetes resource that tracks volume attach/detach operations to nodes
- The `spec` field is **required** and contains three required sub-fields: `attacher`, `source`, and `nodeName`
- **`attacher`** — the name of the volume driver (CSI driver) that must handle the request (returned by `GetPluginName()`)
- **`nodeName`** — the node the volume should be attached to
- **`source`** — identifies the volume; currently only PersistentVolumes can be attached via external attacher; supports `persistentVolumeName` or `inlineVolumeSpec` (for CSIMigration)
- **`inlineVolumeSpec`** — used only for the CSIMigration feature; translates a pod's inline VolumeSource to a PersistentVolumeSpec (beta-level)
- **`status.attached`** (boolean, required) — indicates successful attachment; must only be set by the entity completing the attach (i.e., the external-attacher)
- **`status.attachmentMetadata`** — metadata returned by the attach operation, passed into subsequent `WaitForAttach` or `Mount` calls
- **`status.attachError`** / **`status.detachError`** — capture errors with `message` and `time` fields; messages should not contain sensitive information

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/storage.k8s.io/v1/volumeattachments` | `GET` (list), `POST` (create), `DELETE` (delete collection) |
| `/apis/storage.k8s.io/v1/volumeattachments/{name}` | `GET`, `PUT`, `PATCH`, `DELETE` |
| `/apis/storage.k8s.io/v1/volumeattachments/{name}/status` | `GET`, `PUT`, `PATCH` |
| `/apis/storage.k8s.io/v1/watch/volumeattachments` | `GET` (deprecated — use `watch` parameter instead) |

**Common parameters:**
- `dryRun=All` — process all dry run stages without persisting
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fails on unknown/duplicate fields)

## Relationships

- **PersistentVolume** — VolumeAttachment's `source` references a PV by name or inline spec
- **CSI Drivers** — the `attacher` field maps to a CSI driver name; CSI drivers create/manage VolumeAttachments
- **Nodes** — `nodeName` ties the attachment to a specific cluster node
- **CSIMigration** — the `inlineVolumeSpec` field supports migration of in-tree volume plugins to CSI
- **StorageClass / PVC** — upstream in the storage provisioning chain; VolumeAttachment is the low-level mechanism that connects provisioned volumes to nodes

## Exam-Relevant Points

- VolumeAttachment objects are **non-namespaced** (cluster-scoped)
- The `spec` field is required with three mandatory sub-fields: `attacher`, `source`, `nodeName`
- Only the **external-attacher** should set `status.attached` and `attachmentMetadata` — not users or other controllers
- The `watch` endpoints are **deprecated** — use the `watch` query parameter on list operations instead
- `fieldValidation` default changed from `Ignore` to `Warn` starting in Kubernetes v1.23
- VolumeAttachment is part of the `storage.k8s.io/v1` API group
- Currently only **PersistentVolumes** can be attached via external attacher (inline volumes are future/beta via CSIMigration)

