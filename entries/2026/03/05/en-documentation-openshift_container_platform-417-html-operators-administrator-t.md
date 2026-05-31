---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operators/administrator-tasks
source: sources/en-documentation-openshift_container_platform-417-html-operators-administrator-t.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:20

## Overview
This page covers administrator tasks for managing Operators in OpenShift Container Platform 4.17 using Operator Lifecycle Manager (OLM). It details how to install Operators from OperatorHub (via web console and CLI), configure catalogs and catalog sources, manage Operator updates and approvals, handle Operator conditions and health, delete Operators, and work with platform Operators. It also covers managing custom catalogs using file-based catalog images.

## Key Concepts

- **OperatorHub** is the UI for discovering Operators; it works with OLM to install and manage Operators on a cluster
- **Three installation settings**: Installation Mode (AllNamespaces or SingleNamespace), Update Channel, and Approval Strategy (Automatic or Manual)
- **Subscription object** (`operators.coreos.com/v1alpha1`) links a namespace to an Operator and controls channel, source, version, and approval strategy
- **OperatorGroup** defines target namespaces for RBAC; only one OperatorGroup per namespace is allowed
- **AllNamespaces mode** installs to `openshift-operators` namespace by default; **SingleNamespace mode** requires an explicit OperatorGroup
- **PackageManifest** represents available Operators from catalog sources; queried from `openshift-marketplace` namespace
- **Install modes**: OwnNamespace, SingleNamespace, MultiNamespace, AllNamespaces — each Operator declares which it supports
- **ClusterServiceVersion (CSV)** represents a running Operator version; status should show `Succeeded`
- **InstallPlan** is created when an Operator update is available; must be manually approved if approval strategy is Manual
- **CatalogSource** defines a store of Operators (backed by an index image); types include `grpc` with `image`
- **Catalog priority**: higher priority value wins when same package exists in multiple catalogs (default is 0)
- **Operator conditions**: OLM reads conditions set by Operators via `OperatorCondition` CR (e.g., `Upgradeable` set to False blocks upgrades)
- **Platform Operators** (Tech Preview): installed at cluster creation via `PlatformOperator` API, managed at platform level
- **File-based catalogs (FBC)**: JSON/YAML-based catalog format replacing the deprecated SQLite format; uses `opm` CLI tooling
- **Catalog filtering**: custom catalogs can filter content from default Red Hat catalogs to restrict available Operators

## Commands and Syntax

**List available Operators:**
```bash
oc get packagemanifests -n openshift-marketplace
```

**Inspect an Operator (install modes, channels, versions):**
```bash
oc describe packagemanifests <operator_name> -n openshift-marketplace
```

**Filter Operator from a specific catalog:**
```bash
oc get packagemanifest \
  --selector=catalog=<catalogsource_name> \
  --field-selector metadata.name=<operator_name> \
  -n <catalog_namespace> -o yaml
```

**Create OperatorGroup (SingleNamespace mode):**
```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: <operatorgroup_name>
  namespace: <namespace>
spec:
  targetNamespaces:
  - <namespace>
```

**Create Subscription:**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: <subscription_name>
  namespace: <namespace_per_install_mode>  # openshift-operators for AllNamespaces
spec:
  channel: <channel_name>
  name: <operator_name>
  source: <catalog_name>
  sourceNamespace: openshift-marketplace
  installPlanApproval: Manual  # or Automatic
  startingCSV: <operator.v1.2.3>  # optional: pin to specific version
  config:
    env: [...]
    tolerations: [...]
    resources: {...}
    nodeSelector: {...}
```

**Pin to specific version (requires Manual approval):**
```yaml
spec:
  channel: stable-3.7
  installPlanApproval: Manual
  startingCSV: example-operator.v3.7.10
```

**Check subscription status:**
```bash
oc describe subscription <name> -n <namespace>
```

**Approve a pending install plan:**
```bash
oc patch installplan <install_plan_name> -n <namespace> \
  --type merge --patch '{"spec":{"approved":true}}'
```

**Create a CatalogSource:**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: my-operator-catalog
  namespace: openshift-marketplace
spec:
  sourceType: grpc
  image: <registry>/<namespace>/<index_image>:<tag>
  displayName: My Operator Catalog
  publisher: <publisher_name>
  updateStrategy:
    registryPoll:
      interval: 30m
```

**Set catalog priority:**
```yaml
spec:
  priority: 100  # higher wins; default is 0
```

**Disable default catalog sources:**
```bash
oc patch operatorhub cluster --type json \
  -p '[{"op": "add", "path": "/spec/disableAllDefaultSources", "value": true}]'
```

**Disable a single default catalog:**
```yaml
apiVersion: config.openshift.io/v1
kind: OperatorHub
metadata:
  name: cluster
spec:
  sources:
  - disabled: true
    name: community-operators
```

**Delete an Operator (full cleanup):**
```bash
# 1. Identify CSV
oc get subscription <name> -n <namespace> -o yaml  # note currentCSV
# 2. Delete Subscription
oc delete subscription <name> -n <namespace>
# 3. Delete CSV
oc delete clusterserviceversion <csv_name> -n <namespace>
```

**File-based catalog tooling (opm):**
```bash
opm render <catalog_image> -o yaml > catalog.yaml  # extract catalog
opm validate <catalog_dir>                          # validate catalog
opm init <operator> --default-channel=stable --output yaml > operator.yaml
opm render <bundle_image> --output=yaml >> operator.yaml
```

**Build and push custom catalog image:**
```dockerfile
FROM registry.redhat.io/openshift4/ose-operator-registry-rhel9:v4.17
COPY catalog /configs
RUN ["/bin/opm", "serve", "/configs"]
LABEL operators.operatorframework.io.index.configs.v1=/configs
```

## Relationships

- **OLM** manages the lifecycle of Operators; **OperatorHub** is the discovery frontend
- **Subscription** → triggers **InstallPlan** → installs **ClusterServiceVersion (CSV)**
- **OperatorGroup** controls RBAC scope for Operators in a namespace
- **CatalogSource** feeds **PackageManifest** data to OperatorHub
- **OperatorCondition** CR allows Operators to communicate status back to OLM (e.g., block upgrades)
- **Platform Operators** (Tech Preview) integrate with cluster lifecycle, distinct from standard OLM Operators
- **File-based catalogs** replace deprecated SQLite catalogs; built with `opm` CLI
- Token-based auth clusters (AWS STS, Azure Workload ID, GCP Workload Identity) require **Manual** approval strategy and specific env vars in Subscription config

## Exam-Relevant Points

- **`cluster-admin` is required** to install Operators from OperatorHub
- **AllNamespaces mode** uses namespace `openshift-operators`; **SingleNamespace** requires creating an OperatorGroup (only one per namespace)
- **Manual approval** is required when pinning to a specific version (`startingCSV`) or using token-auth cloud providers (STS/Workload ID)
- Installing with **Manual** approval in a namespace causes **all Operators in that namespace** to use Manual approval and update together
- Default catalog sources live in `openshift-marketplace` namespace: Red Hat Operators, Certified Operators, Community Operators, Marketplace
- To **fully delete an Operator**: delete the Subscription first, then delete the CSV; may also need to clean up CRDs and operand resources
- **CatalogSource** `spec.sourceType: grpc` with `spec.image` is the standard way to add custom catalogs
- **Catalog priority**: when same package exists in multiple catalogs, higher `spec.priority` wins (default 0)
- CSV status `Succeeded` = healthy install; `Copied` status appears in non-target namespaces for AllNamespaces mode
- **`oc get packagemanifests -n openshift-marketplace`** is the command to discover available Operators
- **OperatorCondition** with `Upgradeable=False` blocks OLM from upgrading that Operator
- File-based catalogs use `opm render`, `opm validate`, and a declarative JSON/YAML format
- Disabling all default catalogs: patch `operatorhub/cluster` with `disableAllDefaultSources: true`

