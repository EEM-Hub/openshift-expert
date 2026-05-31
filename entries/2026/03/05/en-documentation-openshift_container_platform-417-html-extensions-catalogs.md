---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extensions/catalogs
source: sources/en-documentation-openshift_container_platform-417-html-extensions-catalogs.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:15

## Overview
File-based catalogs (FBC) are the current catalog format used by Operator Lifecycle Manager (OLM) in OpenShift Container Platform for discovering and sourcing Operators. They replace the older SQLite database format with plain-text JSON/YAML declarative configuration, enabling easier editing, composability, and extensibility. OLM v1 support for FBC is currently Technology Preview. Red Hat also provides several pre-built Operator catalogs.

## Key Concepts
- **File-based catalogs (FBC)**: Plain-text (JSON or YAML) declarative config format, fully backwards-compatible with the older SQLite format
- **Three core highlights**: Editability (direct manipulation with standard JSON/YAML tools like `jq`), Composability (directory-based hierarchy allows combining catalogs), Extensibility (custom tooling can build on the low-level format)
- **Three required OLM schemas per package**: `olm.package` (exactly one), `olm.channel` (at least one), `olm.bundle` (one or more)
- **`olm.deprecations` schema**: Optional; defines deprecation info for packages, bundles, and channels; triggers warning badges in the web console
- **Deprecation reference types**: `olm.package` (entire package → `PackageDeprecated`), `olm.channel` (one channel → `ChannelDeprecated`), `olm.bundle` (one bundle version → `BundleDeprecated`)
- **Properties**: Arbitrary metadata attached to schemas; OLM reserves the `olm.*` prefix
- **Key property types**: `olm.package` (name + version, required on bundles), `olm.gvk` (provided Kubernetes API GVK), `olm.package.required` (dependency on another package), `olm.gvk.required` (dependency on a Kubernetes API)
- **Immutable bundles**: Bundle images and metadata should be treated as immutable; broken bundles require a new release with an upgrade edge, not an in-place fix
- **Duplicate packages/bundles are not permitted** — `opm validate` catches duplicates
- **`.indexignore` files**: Same syntax as `.gitignore`; used to exclude non-catalog files from loading
- **All `olm.*` schemas are reserved**; custom schemas must use a unique prefix (e.g., your domain)
- **Known issue (OCPBUGS-36364)**: OLM v1 cannot authenticate private registries, including Red Hat-provided catalogs

## Commands and Syntax

**Validate a catalog:**
```bash
opm validate <catalog-directory>
```

**Render an Operator image into a catalog file:**
```bash
opm render <image-reference> > <output-file>
```

**Generate a Dockerfile for a catalog:**
```bash
opm generate dockerfile <catalog-directory>
```

**Recommended directory structure:**
```
catalog/
├── packageA/
│   └── index.yaml
├── packageB/
│   ├── .indexignore
│   ├── index.yaml
│   └── objects/
│       └── packageB.v0.1.0.clusterserviceversion.yaml
└── packageC/
    ├── index.json
    └── deprecations.yaml
```

**Channel entry with upgrade edges:**
```yaml
schema: olm.channel
package: my-operator
name: stable
entries:
  - name: my-operator.v1.0.0
  - name: my-operator.v1.1.0
    replaces: my-operator.v1.0.0
    skips: [...]
    skipRange: ">=1.0.0 <1.1.0"
```

**Deprecation example:**
```yaml
schema: olm.deprecations
package: my-operator
entries:
  - reference:
      schema: olm.package
    message: |
      The 'my-operator' package is end of life.
  - reference:
      schema: olm.channel
      name: alpha
    message: |
      The 'alpha' channel is no longer supported.
  - reference:
      schema: olm.bundle
      name: my-operator.v1.68.0
    message: |
      my-operator.v1.68.0 is deprecated.
```

## Relationships
- **OLM (Operator Lifecycle Manager)**: FBC is the catalog format OLM uses to discover and install Operators
- **`opm` CLI**: The primary tool for building, validating, and rendering file-based catalogs
- **CatalogSource / ClusterCatalog**: Kubernetes resources that reference catalog images built from FBC
- **Bundles and CSVs**: `olm.bundle` blobs reference bundle images containing ClusterServiceVersions
- **Upgrade graphs**: Defined via `replaces`, `skips`, and `skipRange` fields in `olm.channel` entries
- **Dependency resolution**: `olm.gvk` and `olm.package.required` properties drive OLM's dependency resolver
- **OperatorHub / Web Console**: Displays deprecation warnings from `olm.deprecations` schema
- **Subscription objects**: Surface deprecation status conditions (`PackageDeprecated`, `ChannelDeprecated`, `BundleDeprecated`)

## Exam-Relevant Points
- FBC uses **JSON or YAML** (not SQLite) — know this is the current/latest format
- Each package requires exactly **one `olm.package`**, at least **one `olm.channel`**, and **one or more `olm.bundle`** blobs
- **`opm validate`** is the command to check catalog validity (catches duplicates, schema violations)
- **`opm render`** converts an existing catalog image into FBC format
- **Bundle immutability**: You cannot fix a broken bundle in-place; you must release a new bundle with an upgrade edge from the broken one
- **`skipRange` warning**: Using `skipRange` prunes skipped versions from the update graph — they become uninstallable
- Use both `skipRange` and `replaces` together to skip versions while keeping incremental upgrades available
- **`.indexignore`** follows `.gitignore` syntax for excluding files
- **Catalog composability**: Combining catalogs is as simple as copying directories together (no duplicates allowed)
- **OLM v1 is Technology Preview** — not supported for production use
- Catalog metadata should be stored in **source control** as the source of truth
- The `olm.package` property on bundles is **required** and must have exactly one instance per bundle

