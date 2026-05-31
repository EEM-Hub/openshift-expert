---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.15/html/operators/understanding-operators
source: sources/en-documentation-openshift_container_platform-415-html-operators-understanding-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:14

## Overview

This page covers the foundational concepts of Operators in OpenShift Container Platform 4.15, including what Operators are, the Operator Framework ecosystem (SDK, OLM, Registry, OperatorHub), the Operator maturity model, packaging formats (bundle format and file-based catalogs), and the catalog system used by Operator Lifecycle Manager (OLM) to discover and install Operators.

## Key Concepts

- **Operators** encode human operational knowledge into software; they package, deploy, and manage Kubernetes applications using Kubernetes APIs and CRDs
- **Operator Framework** consists of four components: Operator SDK, OLM, Operator Registry, and OperatorHub
- **OLM** (Operator Lifecycle Manager) controls installation, upgrade, and RBAC of Operators; deployed by default in OCP 4.15
- **Operator maturity model** defines five phases: Basic Install → Seamless Upgrades → Full Lifecycle → Deep Insights → Auto Pilot
- **Bundle format**: a single Operator version packaged as a non-runnable container image containing Kubernetes manifests and metadata
- **Bundle requirements**: at least one channel, exactly one CSV per bundle, owned CRDs must be present
- **File-based catalogs (FBC)**: plain text (JSON/YAML) declarative format replacing deprecated SQLite format; default since OCP 4.11
- **FBC properties**: editability, composability, extensibility
- **Three FBC schemas**: `olm.package` (one per package), `olm.channel` (at least one per package), `olm.bundle` (one or more per package)
- **olm.deprecations schema**: marks packages, channels, or bundles as deprecated
- **Dependency types**: `olm.package` (version-based), `olm.gvk` (group/version/kind), `olm.constraint` (generic)
- **Channel upgrade edges**: `replaces`, `skips`, `skipRange` control upgrade paths
- **CatalogSource** object references a catalog image; OLM polls it at regular intervals
- **`.indexignore`** files work like `.gitignore` to exclude non-catalog files
- **All `olm.*` schemas are reserved** for OLM-defined schemas; custom schemas need unique prefixes
- Service brokers vs Operators: brokers are not long-running, cannot handle Day 2 operations

## Commands and Syntax

```bash
# opm CLI - create and maintain Operator catalogs
opm validate <catalog-dir>          # Validate a file-based catalog
opm init <package-name>             # Initialize FBC package
opm render <bundle-image>           # Render bundle into FBC format

# Build bundle image
podman build -f bundle.Dockerfile -t <registry>/<bundle-image>:<tag>
podman push <registry>/<bundle-image>:<tag>
```

**Bundle directory structure:**
```
etcd
├── manifests
│   ├── etcdcluster.crd.yaml
│   └── etcdoperator.clusterserviceversion.yaml
└── metadata
    ├── annotations.yaml
    └── dependencies.yaml
```

**File-based catalog structure:**
```
catalog
├── packageA
│   └── index.yaml
├── packageB
│   ├── .indexignore
│   ├── index.yaml
│   └── objects/
└── packageC
    ├── index.json
    └── deprecations.yaml
```

**annotations.yaml keys:**
```yaml
annotations:
  operators.operatorframework.io.bundle.mediatype.v1: "registry+v1"
  operators.operatorframework.io.bundle.manifests.v1: "manifests/"
  operators.operatorframework.io.bundle.metadata.v1: "metadata/"
  operators.operatorframework.io.bundle.package.v1: "test-operator"
  operators.operatorframework.io.bundle.channels.v1: "beta,stable"
  operators.operatorframework.io.bundle.channel.default.v1: "stable"
```

**dependencies.yaml example:**
```yaml
dependencies:
  - type: olm.package
    value:
      packageName: prometheus
      version: ">0.27.0"
  - type: olm.gvk
    value:
      group: etcd.database.coreos.com
      kind: EtcdCluster
      version: v1beta2
```

**olm.deprecations example:**
```yaml
schema: olm.deprecations
package: my-operator
entries:
  - reference:
      schema: olm.package
    message: "Package is end of life"
  - reference:
      schema: olm.channel
      name: alpha
    message: "Channel is deprecated"
  - reference:
      schema: olm.bundle
      name: my-operator.v1.0.0
    message: "Bundle has a CVE"
```

## Relationships

- **OLM** uses **CatalogSource** objects to reference catalog images and poll for updates
- **Operator SDK** supports building Operators with **Helm**, **Go**, and **Ansible** (mapped to maturity model capabilities)
- **Bundle images** are stored in **container registries** (e.g., Quay) and referenced by catalogs
- **CRDs** define the custom resources that Operators manage; CSV declares which CRDs an Operator owns/requires
- **Channels** provide upgrade paths; **Subscriptions** connect users to channels
- **File-based catalogs** replaced **SQLite database format** (deprecated since OCP 4.11)
- **`opm` CLI** bridges bundle format and catalog management
- Connects to: CatalogSource configuration, Subscription objects, OperatorHub UI, disconnected installation mirroring

## Exam-Relevant Points

- OLM is deployed **by default** in OpenShift Container Platform 4.15
- OperatorHub is deployed **by default** in OpenShift Container Platform
- The five Operator maturity levels: Basic Install → Seamless Upgrades → Full Lifecycle → Deep Insights → Auto Pilot
- A bundle must have **exactly one CSV** and **at least one channel**
- File-based catalogs became the **default format since OCP 4.11**; SQLite format is **deprecated**
- Three required FBC schemas per package: `olm.package` (exactly one), `olm.channel` (at least one), `olm.bundle` (one or more)
- **`annotations.yaml` is authoritative** over other sources in case of mismatch
- Three dependency types: `olm.package`, `olm.gvk`, `olm.constraint`
- **`skipRange`** prunes skipped versions from the update graph — they become uninstallable
- Use both `skipRange` and `replaces` together to skip versions while keeping them installable
- Duplicate packages/bundles within a package are **not permitted** in file-based catalogs
- `opm validate` is the command to validate catalogs
- Optional bundle objects (ConfigMap, Secret, Service, ServiceMonitor, etc.) have their lifecycle managed by OLM alongside the CSV
- The `olm.deprecations` schema requires a `package` value matching an existing `olm.package`, and each entry's `message` is required

