---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/preprovisioningimage-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-preprov.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:32



## Overview

The `PreprovisioningImage` is a Metal3 (`metal3.io/v1alpha1`) custom resource in OpenShift Container Platform that manages pre-provisioning images used during bare metal host provisioning. It defines the desired image format and architecture, and tracks the status of built images (ISO or initrd) that bare metal hosts download during the provisioning process.

## Key Concepts

- **API Group/Version**: `metal3.io/v1alpha1` — part of the Metal3 bare metal provisioning stack
- **Resource type**: `object`, namespaced resource
- **Spec fields**:
  - `acceptFormats` — list of acceptable image formats (e.g., iso, initrd)
  - `architecture` — target processor architecture for the image
  - `networkDataName` — name of a Secret containing network data to embed in the image
- **Status fields**:
  - `imageUrl` — URL to download the built image
  - `kernelUrl` — URL to download the kernel (initrd images only)
  - `extraKernelParams` — extra kernel boot parameters (initrd images only)
  - `format` — the actual format of the available image (`iso` or `initrd`)
  - `architecture` — the architecture the image was built for
  - `networkData` — reference to the Secret version used to build the image (with `name` and `version`)
  - `conditions` — standard Kubernetes conditions array (Available, Progressing, Degraded)
- **Condition fields** (required): `lastTransitionTime`, `message`, `reason`, `status`, `type`

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/metal3.io/v1alpha1/preprovisioningimages` | GET (list all) |
| `/apis/metal3.io/v1alpha1/namespaces/{namespace}/preprovisioningimages` | GET, POST, DELETE (collection) |
| `/apis/metal3.io/v1alpha1/namespaces/{namespace}/preprovisioningimages/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/metal3.io/v1alpha1/namespaces/{namespace}/preprovisioningimages/{name}/status` | GET, PUT, PATCH |

**Query parameters for mutations**: `dryRun` (set to `All` for dry run), `fieldValidation` (`Ignore`, `Warn`, `Strict`).

## Relationships

- **Metal3 / Bare Metal Provisioning**: Part of the Metal3 stack alongside `BareMetalHost`, `HardwareData`, and other `metal3.io` resources
- **Secrets**: References Kubernetes Secrets for network data (`networkDataName`)
- **Bare Metal Host provisioning flow**: PreprovisioningImages are consumed during the PXE/ISO boot phase of bare metal host deployment
- **Image formats**: Supports both ISO and initrd boot images, with initrd-specific fields (`kernelUrl`, `extraKernelParams`)

## Exam-Relevant Points

- `PreprovisioningImage` belongs to API group `metal3.io/v1alpha1` — not a core Kubernetes resource
- Two image formats: **iso** and **initrd**; kernel-related fields (`kernelUrl`, `extraKernelParams`) only apply to initrd
- Network data is injected via a **Secret** referenced by name in the spec
- The resource is **namespaced** (not cluster-scoped)
- Standard Kubernetes conditions pattern is used for status reporting with required fields: `lastTransitionTime`, `message`, `reason`, `status`, `type`
- `fieldValidation` default changed from `Ignore` (pre-v1.23) to `Warn` (v1.23+)

