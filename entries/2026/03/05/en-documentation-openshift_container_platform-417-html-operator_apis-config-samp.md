---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/config-samples-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-config-samp.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:06



## Overview

The Config resource (`samples.operator.openshift.io/v1`) defines the configuration and status for the **Samples Operator** in OpenShift. This operator manages sample ImageStreams and Templates in the `openshift` namespace, controlling which content is created, updated, or skipped, and which registry serves the image content.

## Key Concepts

- **Samples Operator** manages sample ImageStreams and Templates that ship with OpenShift, placing them in the `openshift` namespace.
- **Config** is the custom resource (CR) that controls the Samples Operator's behavior — it is a cluster-scoped, singleton-style resource.
- **managementState** has three modes:
  - `Managed` — operator actively reconciles samples (default)
  - `Unmanaged` — operator ignores updates to its watched resources
  - `Removed` — operator deletes all managed ImageStreams, Templates, and the registry secret
- **samplesRegistry** — specifies the registry for ImageStream image content; defaults to `registry.redhat.io` for OCP content.
- **skippedImagestreams** / **skippedTemplates** — arrays of names the operator should NOT create or update. Admins must still manually delete existing content; the operator simply won't recreate it.
- **architectures** — controls which hardware architectures to install samples for; supported values: `x86_64`, `ppc64le`, `s390x`.
- **Compatibility level 1** — stable within a major release for at least 12 months or 3 minor releases.

## Commands and Syntax

```yaml
apiVersion: samples.operator.openshift.io/v1
kind: Config
metadata:
  name: cluster
spec:
  managementState: Managed          # Managed | Unmanaged | Removed
  samplesRegistry: registry.redhat.io
  architectures:
    - x86_64
  skippedImagestreams:
    - jenkins
    - nodejs
  skippedTemplates:
    - cakephp-mysql-example
```

**API endpoints:**
- `GET/POST/DELETE /apis/samples.operator.openshift.io/v1/configs` — list/create/delete Config objects
- `GET/PUT/PATCH/DELETE /apis/samples.operator.openshift.io/v1/configs/{name}` — CRUD on a specific Config
- `GET/PUT/PATCH /apis/samples.operator.openshift.io/v1/configs/{name}/status` — read/update status subresource

## Relationships

- **ImageStreams & Templates** — the Samples Operator creates and manages these in the `openshift` namespace; the Config CR controls which ones exist.
- **Cluster Samples Operator** — one of the default platform operators; its lifecycle is managed by the Cluster Version Operator (CVO).
- **Registry configuration** — the `samplesRegistry` field ties into cluster-wide image registry and pull-secret configuration.
- **Operator Framework** — follows the standard OpenShift operator pattern with `managementState` and condition-based status reporting.

## Exam-Relevant Points

- The Samples Operator Config resource name is typically `cluster` and is cluster-scoped.
- Setting `managementState: Removed` causes the operator to **delete** all managed ImageStreams, Templates, and the registry secret — this is how you disable samples.
- To prevent the operator from managing specific ImageStreams/Templates without removing all samples, use `skippedImagestreams` and `skippedTemplates` — but you must **manually delete** existing resources; the operator only stops recreating them.
- Default registry for samples is `registry.redhat.io`.
- The status includes **conditions** (with `type`, `status`, `reason`, `message`) following the standard Kubernetes condition pattern.
- Supported architectures: `x86_64`, `ppc64le`, `s390x`.

