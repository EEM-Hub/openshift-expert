---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/operatorhub-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-operatorhub-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:54



## Overview

The OperatorHub resource (`config.openshift.io/v1`) is a cluster-scoped configuration API that controls the state of default hub sources (catalog sources) for OperatorHub in OpenShift. It allows administrators to enable or disable the default operator catalog sources that ship with OpenShift. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **OperatorHub** is a cluster-level config resource — not namespaced, managed via `config.openshift.io/v1`
- Controls **default hub sources** only (e.g., Red Hat Operators, Certified Operators, Community Operators, Red Hat Marketplace)
- `spec.disableAllDefaultSources` (boolean) — when `true`, disables all default catalog sources at once; individual entries in `sources` can re-enable specific ones
- `spec.sources[]` — array of `HubSource` objects with `name` (string) and `disabled` (boolean) fields
- `status.sources[]` — reflects the actual applied state of each hub source, includes `name`, `disabled`, `status`, and `message` fields
- The status block always reflects the current state of default hub sources regardless of spec configuration
- Precedence: if `disableAllDefaultSources` is `true` and `sources` is non-empty, the `sources` entries take precedence

## Commands and Syntax

```yaml
apiVersion: config.openshift.io/v1
kind: OperatorHub
metadata:
  name: cluster
spec:
  disableAllDefaultSources: true   # disable all default catalogs
  sources:
    - name: redhat-operators
      disabled: false              # re-enable just this one
    - name: community-operators
      disabled: true
```

**API Endpoints:**
- `GET/POST/DELETE /apis/config.openshift.io/v1/operatorhubs` — list/create/delete collection
- `GET/PUT/PATCH/DELETE /apis/config.openshift.io/v1/operatorhubs/{name}` — CRUD on specific resource
- `GET/PUT/PATCH /apis/config.openshift.io/v1/operatorhubs/{name}/status` — read/update status subresource

**CLI equivalent:**
```bash
oc get operatorhub cluster -o yaml
oc patch operatorhub cluster --type merge -p '{"spec":{"disableAllDefaultSources":true}}'
```

## Relationships

- **CatalogSource**: OperatorHub controls which *default* CatalogSources are active; custom CatalogSources are not affected
- **OLM (Operator Lifecycle Manager)**: OperatorHub feeds into OLM's catalog resolution — disabling sources removes operators from the OperatorHub UI
- **Disconnected/Air-gapped installs**: Commonly `disableAllDefaultSources: true` is set because the cluster cannot reach external registries; custom mirrored CatalogSources are used instead
- **Marketplace Operator**: Manages the reconciliation of OperatorHub config into actual CatalogSource objects

## Exam-Relevant Points

- The resource name is always `cluster` (singleton pattern like other `config.openshift.io` resources)
- Setting `disableAllDefaultSources: true` is a **required step for disconnected installations**
- Individual sources can be selectively enabled/disabled via the `spec.sources[]` array
- The `status.sources[]` array shows the **actual applied state** including error messages — useful for troubleshooting
- This is a **Compatibility Level 1** API (stable, supported)
- Know the difference: OperatorHub config controls *default* catalog sources only; custom CatalogSource resources are managed separately in their respective namespaces

