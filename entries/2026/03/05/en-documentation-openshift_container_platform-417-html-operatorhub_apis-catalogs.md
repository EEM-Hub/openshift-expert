---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis/catalogsource-operators-coreos-com-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis-catalogs.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:16

## Overview

The CatalogSource custom resource (`operators.coreos.com/v1alpha1`) defines a repository of ClusterServiceVersions (CSVs), CustomResourceDefinitions (CRDs), and operator packages for the Operator Lifecycle Manager (OLM) in OpenShift. It tells OLM where to find operators that can be installed on the cluster, serving as the backing store for OperatorHub content.

## Key Concepts

- **CatalogSource** is a namespaced custom resource that points OLM to a catalog of available operators
- **sourceType** is the only required field in `.spec` — it determines how the catalog is served
- **Source types**:
  - `grpc` — uses a container image (`image` field) or a pre-existing registry (`address` field); most common type
  - `configmap` — backed by a ConfigMap (uses `configMap` field)
- When `image` is set on a grpc source, OLM creates a pod to serve the catalog; the `address` field is ignored
- **priority** (int32) controls which catalog source the dependency resolver prefers — higher value = higher priority; default is 0; ties broken lexicographically by name
- **updateStrategy** defines polling interval for discovering updated catalog images
- **secrets** — list of secrets for accessing private catalog content (keep small since each is tried per entry)
- **runAsRoot** — allows running the catalog pod as root for older catalog images that require it
- **grpcPodConfig** — fine-grained control over the catalog pod (only for grpc+image sources):
  - `securityContextConfig`: `legacy` or `restricted` (for Pod Security Admission compliance)
  - `memoryTarget`: sets `$GOMEMLIMIT` for the gRPC server; useful for large catalogs or reducing footprint
  - `extractContent`: extracts metadata from file-based catalog index images
  - Standard Kubernetes scheduling: `affinity`, `nodeSelector`, `tolerations`, `priorityClassName`

## Commands and Syntax

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: my-catalog
  namespace: openshift-marketplace
spec:
  sourceType: grpc
  image: registry.example.com/my-operator-index:v1
  displayName: "My Catalog"
  publisher: "My Org"
  priority: 100
  updateStrategy:
    registryPoll:
      interval: 10m
  grpcPodConfig:
    securityContextConfig: restricted
    memoryTarget: 64Mi
    nodeSelector:
      node-role.kubernetes.io/infra: ""
```

```yaml
# ConfigMap-backed catalog source
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: my-configmap-catalog
spec:
  sourceType: configmap
  configMap: my-operator-configmap
```

## Relationships

- **OperatorHub** — CatalogSources populate the OperatorHub UI in the OpenShift web console
- **OLM (Operator Lifecycle Manager)** — consumes CatalogSources to resolve operator dependencies and installations
- **Subscriptions** — reference a CatalogSource to specify where an operator should be installed from
- **ClusterServiceVersion (CSV)** — the operator metadata objects stored within a catalog
- **Pod Security Admission (PSA)** — `securityContextConfig` in grpcPodConfig controls whether catalog pods run in `restricted` or `legacy` mode
- **File-Based Catalogs (FBC)** — the `extractContent` feature requires FBC format in the index image

## Exam-Relevant Points

- `sourceType` is the **only required spec field** — know the difference between `grpc` and `configmap` types
- For grpc sources, `image` takes precedence over `address` — if both are set, `address` is ignored
- **Priority** determines catalog preference during dependency resolution — higher number wins
- `securityContextConfig` values are `legacy` or `restricted`; use `legacy` for older catalog images that can't run non-root
- `runAsRoot: true` is needed only for older catalog images
- CatalogSources are typically created in `openshift-marketplace` namespace
- `memoryTarget` sets `$GOMEMLIMIT` and is a **soft** memory limit — tip: double the size of `/tmp/cache/cache/packages.json` for a good approximation
- Default catalog sources ship with OpenShift: `redhat-operators`, `certified-operators`, `community-operators`, `redhat-marketplace`

