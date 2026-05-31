---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/dataimage-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-dataima.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:30



## Overview
The DataImage resource (`metal3.io/v1alpha1`) is a Metal3 provisioning API in OpenShift Container Platform that allows attaching data images (specified by URL) to BareMetalHost resources. It is a namespaced, alpha-level custom resource used in bare-metal provisioning workflows.

## Key Concepts
- **DataImage** is a CRD from the Metal3 project (`metal3.io/v1alpha1`), not a core OpenShift API
- The only required spec field is `url` — the address of the data image to attach to a BareMetalHost
- Status tracks: `attachedImage` (currently attached image URL), `error` (count + message for attach/detach failures), and `lastReconciled` (timestamp)
- The error status object requires both `count` and `message` fields
- This is an **alpha API** (`v1alpha1`), meaning it is subject to change and not guaranteed stable

## Commands and Syntax
**API Endpoints:**
- `GET /apis/metal3.io/v1alpha1/dataimages` — list all DataImages cluster-wide
- `GET/POST/DELETE /apis/metal3.io/v1alpha1/namespaces/{namespace}/dataimages` — namespaced CRUD
- `GET/PUT/PATCH/DELETE /apis/metal3.io/v1alpha1/namespaces/{namespace}/dataimages/{name}` — single resource operations
- `GET/PUT/PATCH /apis/metal3.io/v1alpha1/namespaces/{namespace}/dataimages/{name}/status` — status subresource

**Minimal DataImage manifest:**
```yaml
apiVersion: metal3.io/v1alpha1
kind: DataImage
metadata:
  name: my-dataimage
  namespace: openshift-machine-api
spec:
  url: "http://example.com/data.img"
```

**Common query parameters:** `dryRun` (set to `All` for dry-run), `fieldValidation` (`Ignore`, `Warn`, `Strict`)

## Relationships
- **BareMetalHost**: DataImage attaches a data image to a BareMetalHost — they are tightly coupled in bare-metal provisioning workflows
- **Metal3 ecosystem**: Part of the `metal3.io` API group alongside BareMetalHost, FirmwareSchema, HostFirmwareSettings, etc.
- **Bare-metal provisioning**: Relevant only to bare-metal deployments using the Metal3 provisioner (Ironic-based)
- **Provisioning APIs**: One of several Metal3 CRDs documented under OpenShift's Provisioning APIs

## Exam-Relevant Points
- DataImage belongs to API group `metal3.io/v1alpha1` — know the API group and version
- The resource is **namespaced** (not cluster-scoped)
- The only required spec field is `url`
- The status subresource is separately accessible via its own endpoint (`/status`)
- `fieldValidation` supports three modes: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (rejects unknown/duplicate fields)
- DataImage is specific to **bare-metal provisioning** — it does not apply to cloud-based or virtualized deployments

