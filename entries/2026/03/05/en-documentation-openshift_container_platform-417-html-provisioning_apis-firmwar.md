---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/provisioning_apis/firmwareschema-metal3-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-provisioning_apis-firmwar.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:30



## Overview
The FirmwareSchema resource (`metal3.io/v1alpha1`) is a Metal3 API object in OpenShift that defines the schema for bare-metal server firmware settings. It describes the structure, types, constraints, and allowable values for BIOS/firmware configuration parameters, enabling validated firmware management of BareMetalHost resources.

## Key Concepts
- **FirmwareSchema** is a namespaced custom resource under the `metal3.io/v1alpha1` API group
- It maps firmware setting names to their schemas, describing each setting's type, constraints, and allowed values
- The `.spec.schema` field is a map of firmware setting names to schema objects — this is the only required field
- Each schema entry can specify:
  - `attribute_type` — the type of setting (e.g., Enumeration, Integer, String)
  - `allowable_values` — valid values for Enumeration-type settings
  - `lower_bound` / `upper_bound` — range limits for Integer-type settings
  - `min_length` / `max_length` — length constraints for String-type settings
  - `read_only` — whether the setting can be modified
  - `unique` — whether the value is node-specific (e.g., serial numbers)
- `hardwareModel` and `hardwareVendor` in `.spec` associate the schema with specific hardware

## Commands and Syntax
API endpoints:
```
# List all FirmwareSchemas (cluster-wide)
GET /apis/metal3.io/v1alpha1/firmwareschemas

# Namespaced operations
GET    /apis/metal3.io/v1alpha1/namespaces/{namespace}/firmwareschemas
POST   /apis/metal3.io/v1alpha1/namespaces/{namespace}/firmwareschemas
DELETE /apis/metal3.io/v1alpha1/namespaces/{namespace}/firmwareschemas

# Single resource operations
GET    /apis/metal3.io/v1alpha1/namespaces/{namespace}/firmwareschemas/{name}
PUT    /apis/metal3.io/v1alpha1/namespaces/{namespace}/firmwareschemas/{name}
PATCH  /apis/metal3.io/v1alpha1/namespaces/{namespace}/firmwareschemas/{name}
DELETE /apis/metal3.io/v1alpha1/namespaces/{namespace}/firmwareschemas/{name}
```

Supports `dryRun` and `fieldValidation` query parameters on mutating operations.

## Relationships
- Part of the **Metal3 bare-metal provisioning** stack alongside `BareMetalHost`, `HostFirmwareSettings`, and `HostFirmwareComponents`
- Used to **validate firmware settings** applied to BareMetalHosts — the schema defines what values are acceptable
- Tied to specific `hardwareVendor` and `hardwareModel` combinations, meaning different hardware may have different schemas
- Works within the broader OpenShift **Provisioning APIs** category

## Exam-Relevant Points
- FirmwareSchema belongs to API group `metal3.io/v1alpha1` — not a core Kubernetes resource
- The only required field in `.spec` is `schema`
- The `read_only` field indicates settings that cannot be changed by the user
- The `unique` field flags node-specific values like serial numbers
- Supports standard Kubernetes CRUD operations plus collection DELETE
- This is a **namespaced** resource (endpoints include `{namespace}`)

