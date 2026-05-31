---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operators/understanding-operators
source: sources/en-documentation-openshift_container_platform-417-html-operators-understanding-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:22

## Overview

This page covers the foundational concepts of Operators in OpenShift Container Platform 4.17, including what Operators are, the Operator Framework ecosystem (SDK, OLM, Registry, OperatorHub), the Operator maturity model, packaging formats (bundle format and file-based catalogs), and the detailed schemas and tooling used to build, distribute, and manage Operators via Operator Lifecycle Manager (OLM).

## Key Concepts

- **Operators** encode human operational knowledge into software that manages Kubernetes applications, handling Day 2 operations like upgrades, failover, backups, and scaling automatically.
- **Operator Framework** consists of four components: **Operator SDK**, **Operator Lifecycle Manager (OLM)**, **Operator Registry**, and **OperatorHub**.
- **OLM** is deployed by default in OCP 4.17 and controls installation, upgrade, and RBAC of Operators.
- **OperatorHub** is a web console for cluster admins to discover and install Operators; deployed by default.
- **Operator maturity model** defines five phases: Basic Install → Seamless Upgrades → Full Lifecycle → Deep Insights → Auto Pilot. These map to Helm (lower maturity), Ansible, and Go (higher maturity) SDK capabilities.
- **Bundle format**: packages a single Operator version as a non-runnable container image containing Kubernetes manifests and metadata. Each bundle has exactly one CSV.
- **File-based catalogs (FBC)**: plain-text (JSON/YAML) declarative format replacing the deprecated SQLite database format. Default since OCP 4.11.
- FBC enables **editing**, **composability** (combine catalogs via directory operations), and **extensibility** (custom tooling on top of low-level format).
- Three FBC schemas: `olm.package` (one per package), `olm.channel` (at least one per package), `olm.bundle` (one or more per package).
- **`olm.deprecations` schema**: allows deprecating entire packages, channels, or specific bundles with custom messages.
- **CRDs** (Custom Resource Definitions) extend Kubernetes APIs so custom objects look and act like native Kubernetes objects.
- **Cluster Service Version (CSV)**: describes a single version of an Operator, including its metadata, RBAC, and deployment.
- **Dependency types**: `olm.package` (version-based), `olm.gvk` (API group/version/kind), `olm.constraint` (generic constraints).
- **Catalog images** are built with `opm` and referenced by `CatalogSource` objects on-cluster.
- **RukPak** (Tech Preview in 4.17) is the next-gen OLM packaging component using `BundleDeployment` API.

## Commands and Syntax

```bash
# Build a file-based catalog image
opm generate dockerfile <catalog_dir>
podman build . -f <catalog_dir>.Dockerfile -t <registry>/<catalog_image>:<tag>
podman push <registry>/<catalog_image>:<tag>

# Validate a catalog
opm validate <catalog_dir>

# Initialize a new catalog with an operator package
opm init <operator_name> --default-channel=<channel> --icon=<icon_path> --description=<desc> --output json

# Render a bundle image into FBC format
opm render <bundle_image> --output=yaml

# Serve a catalog via gRPC
opm serve <catalog_dir> -p 50051

# Create a catalog source on cluster
cat <<EOF | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: my-catalog
  namespace: openshift-marketplace
spec:
  sourceType: grpc
  image: <registry>/<catalog_image>:<tag>
  displayName: My Catalog
  updateStrategy:
    registryPoll:
      interval: 10m
EOF
```

**Bundle format directory structure:**
```
etcd/
├── manifests/
│   ├── etcdcluster.crd.yaml
│   └── etcdoperator.clusterserviceversion.yaml
└── metadata/
    ├── annotations.yaml
    └── dependencies.yaml
```

**File-based catalog structure:**
```
catalog/
├── packageA/
│   └── index.yaml
├── packageB/
│   └── index.yaml
└── packageC/
    └── index.json
```

**Key annotations.yaml fields:**
- `operators.operatorframework.io.bundle.package.v1` — package name
- `operators.operatorframework.io.bundle.channels.v1` — channel list
- `operators.operatorframework.io.bundle.channel.default.v1` — default channel

## Relationships

- **OLM ↔ CatalogSource**: OLM polls CatalogSource images to discover available Operators
- **Operator SDK → Bundle format → Operator Registry → OLM**: the build-to-deploy pipeline
- **CRDs ↔ CSV**: CSVs declare ownership of CRDs; owned CRDs must exist in the bundle
- **Channels → Upgrade graphs**: `replaces`, `skips`, and `skipRange` define upgrade paths within channels
- **File-based catalogs → `opm` CLI**: `opm validate`, `opm render`, `opm serve` are key tools
- **RukPak** (Tech Preview) relates to future OLM v1 direction using `BundleDeployment` API
- **OperatorHub** connects to Operator Registry/CatalogSource for discovery UI
- Related topics: dependency resolution, custom catalogs, disconnected installs (oc-mirror)

## Exam-Relevant Points

- **OLM is deployed by default** in OCP 4.17 and manages Operator installation, upgrades, and RBAC
- **OperatorHub is deployed by default** in OCP for Operator discovery
- **File-based catalogs are the default format since OCP 4.11**; SQLite format is deprecated
- Every bundle must have **exactly one CSV** and **at least one channel**
- The three FBC schemas: **`olm.package`** (exactly one per package), **`olm.channel`** (at least one), **`olm.bundle`** (one or more)
- **`opm validate`** checks catalog validity; duplicate packages/bundles are not permitted
- The **Operator maturity model** has 5 levels: Basic Install, Seamless Upgrades, Full Lifecycle, Deep Insights, Auto Pilot
- **Operator SDK** supports three types: **Helm**, **Ansible**, and **Go** (Go enables highest maturity)
- Bundle **dependency types**: `olm.package`, `olm.gvk`, `olm.constraint`
- **`skipRange`** prunes versions from the update graph; combine with `replaces` to keep incremental upgrades available
- **`.indexignore`** files follow `.gitignore` syntax for excluding files from FBC loading
- Optional bundle objects (e.g., `ConfigMap`, `Secret`, `ServiceMonitor`) have their lifecycle managed by OLM alongside the CSV
- All `olm.*` schema prefixes are **reserved**; custom schemas must use a unique prefix (e.g., your domain)
- **RukPak** is Tech Preview in 4.17 — not GA

