---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extension_apis/customresourcedefinition-apiextensions-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-extension_apis-customreso.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:12

## Overview

This page is the API reference for the `CustomResourceDefinition` (CRD) resource in OpenShift Container Platform 4.17, part of the `apiextensions.k8s.io/v1` API group. It details the full specification, status fields, and REST API endpoints for creating and managing CRDs, which allow users to extend the Kubernetes API with custom resource types.

## Key Concepts

- A **CustomResourceDefinition (CRD)** represents a resource that should be exposed on the API server; its name MUST follow the format `<.spec.names.plural>.<.spec.group>`
- CRDs are of type `object` with `spec` as the only required top-level field
- **Scope** determines whether a custom resource is `Cluster`-scoped or `Namespaced`-scoped
- **Versions** define all API versions of the custom resource; version sorting follows "kube-like" ordering: GA > beta > alpha, then by major/minor version (e.g., v10, v2, v1, v11beta2, v3beta1, v12alpha1)
- Exactly **one version** must have `storage: true` — this is the version used when persisting to etcd
- Each version has `served` (boolean) controlling whether it's available via REST APIs
- **Conversion strategies**: `None` (only changes apiVersion) or `Webhook` (calls external webhook for conversion between versions)
- **preserveUnknownFields** is deprecated in favor of `x-preserve-unknown-fields` in the OpenAPI v3 schema
- **Subresources**: `status` (exposes `/status` endpoint, separating status updates from spec updates) and `scale` (enables HPA integration)
- The **status subresource** ensures PUT/POST/PATCH to the main resource ignores `.status` changes, and PUT to `/status` ignores everything except `.status`
- **Scale subresource** requires `specReplicasPath` and `statusReplicasPath`; `labelSelectorPath` is needed for HPA
- **additionalPrinterColumns** customize `kubectl get` table output using jsonPath expressions
- **selectableFields** allow up to 8 fields to be used as field selectors (must be string, boolean, or integer types)
- **storedVersions** in status tracks all versions ever persisted to etcd, enabling migration tracking
- Status conditions include types: `Established`, `NamesAccepted`, and `Terminating`

## Commands and Syntax

**API Endpoints:**
```
# List/Create CRDs
GET/POST/DELETE  /apis/apiextensions.k8s.io/v1/customresourcedefinitions

# Single CRD operations
GET/PUT/PATCH/DELETE  /apis/apiextensions.k8s.io/v1/customresourcedefinitions/{name}

# CRD status
GET/PUT/PATCH  /apis/apiextensions.k8s.io/v1/customresourcedefinitions/{name}/status

# Watch (deprecated — use 'watch' parameter on list instead)
GET  /apis/apiextensions.k8s.io/v1/watch/customresourcedefinitions
GET  /apis/apiextensions.k8s.io/v1/watch/customresourcedefinitions/{name}
```

**Key spec fields (required):**
```yaml
spec:
  group: <api-group>          # required
  names:                       # required
    plural: <plural-name>      # required, must be lowercase
    kind: <KindName>           # required, CamelCase singular
    shortNames: [<short>]      # optional
    categories: [<cat>]        # optional (e.g., 'all')
  scope: Cluster|Namespaced    # required
  versions:                    # required
  - name: v1                   # required
    served: true               # required
    storage: true              # required (exactly one must be true)
    schema:
      openAPIV3Schema: {}      # OpenAPI v3 validation schema
    subresources:
      status: {}
      scale:
        specReplicasPath: .spec.replicas
        statusReplicasPath: .status.replicas
    additionalPrinterColumns:
    - name: Column
      type: string
      jsonPath: .spec.field
```

**Query parameters for mutations:** `dryRun` (value: `All`) and `fieldValidation` (`Ignore`, `Warn`, `Strict` — default `Warn` in v1.23+)

## Relationships

- **Operators and OLM**: Operators typically create CRDs to define their custom APIs; OLM manages CRD lifecycle
- **RBAC**: Access to custom resources requires appropriate ClusterRoles/Roles referencing the CRD's API group and resource name
- **Webhooks**: Conversion webhooks connect CRDs to the admission/conversion webhook infrastructure (requires TLS, service references)
- **HPA**: Scale subresource enables HorizontalPodAutoscaler integration for custom resources
- **API Discovery**: CRD names, shortNames, and categories appear in API discovery and affect `kubectl` behavior
- **etcd storage**: The `storage` version flag and `storedVersions` status field relate to etcd data migration

## Exam-Relevant Points

- CRD naming convention: name must be `<plural>.<group>` — this is enforced
- Scope can only be `Cluster` or `Namespaced`
- Exactly one version must have `storage: true`
- `served: true/false` controls API availability per version
- Conversion strategies are `None` or `Webhook` — webhook requires `preserveUnknownFields: false`
- The status subresource separates spec and status updates (important for controller patterns)
- `fieldValidation` defaults: `Ignore` before v1.23, `Warn` in v1.23+; `Strict` rejects unknown/duplicate fields
- Watch endpoints are deprecated in favor of the `watch` query parameter on list operations
- `additionalPrinterColumns` requires `name`, `type`, and `jsonPath`
- Maximum of 8 selectable fields allowed per version
- `shortNames` and `categories` affect `kubectl` command behavior (e.g., `kubectl get all`)

