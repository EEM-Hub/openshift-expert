---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/hostfirmwaresettings-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-hostfir.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:31



## Overview

The `HostFirmwareSettings` resource (`metal3.io/v1alpha1`) is a Metal3 API object in OpenShift that represents and manages BIOS/firmware settings for bare-metal hosts. It follows a spec/status pattern where desired firmware settings are declared in `.spec.settings` and the observed (actual) firmware state is reflected in `.status.settings`, with schema validation tracked via conditions.

## Key Concepts

- **API Group/Version**: `metal3.io/v1alpha1` — part of the Metal3 bare-metal provisioning stack, not a core Kubernetes or OpenShift API
- **Purpose**: Provides a declarative way to view and manage firmware (BIOS) settings on bare-metal hosts
- **Spec vs Status pattern**:
  - `.spec.settings` — desired firmware settings as name/value pairs (type: `integer-or-string`)
  - `.status.settings` — observed/actual firmware settings as name/value pairs (type: `string`)
- **Schema validation**: `.status.conditions` tracks whether the settings in `.spec` are valid according to the firmware schema
- **FirmwareSchema reference**: `.status.schema` points to a `FirmwareSchema` resource (by `name` and `namespace`) that describes the allowed firmware settings; defaults to the same namespace but can be overridden
- **Standard Kubernetes conditions**: Uses `metav1.Condition` with required fields: `lastTransitionTime`, `message`, `reason`, `status`, `type`
- **Namespaced resource**: operates within a specific namespace

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/metal3.io/v1alpha1/hostfirmwaresettings` | GET (list all) |
| `/apis/metal3.io/v1alpha1/namespaces/{namespace}/hostfirmwaresettings` | GET, POST, DELETE (collection) |
| `/apis/metal3.io/v1alpha1/namespaces/{namespace}/hostfirmwaresettings/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/metal3.io/v1alpha1/namespaces/{namespace}/hostfirmwaresettings/{name}/status` | GET, PUT, PATCH |

**Common parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn`, `Strict`)

## Relationships

- **BareMetalHost** — `HostFirmwareSettings` is created per bare-metal host and corresponds to a `BareMetalHost` resource
- **FirmwareSchema** — referenced from `.status.schema`; defines the valid settings, types, and allowed values for the firmware
- **Metal3 / Ironic** — part of the Metal3 bare-metal provisioning ecosystem that uses Ironic under the hood
- **Provisioning APIs** — sits alongside other Metal3 CRDs like `BareMetalHost`, `PreprovisioningImage`, and `HardwareData`

## Exam-Relevant Points

- `HostFirmwareSettings` belongs to API group `metal3.io/v1alpha1`, not a core OpenShift API
- The resource is **namespaced** — firmware settings are scoped to a namespace
- `.spec.settings` is the **only required field** in the spec — it holds desired BIOS/firmware name/value pairs
- `.status.settings` is required in status and reflects the **actual** firmware state
- Conditions track **schema validation** of spec settings, not host health
- The `FirmwareSchema` reference in status requires both `name` and `namespace`
- `fieldValidation=Strict` rejects unknown or duplicate fields (default changed to `Warn` in Kubernetes v1.23+)
- This resource is relevant to **bare-metal IPI (Installer-Provisioned Infrastructure)** deployments, not virtualized or cloud-based clusters

