---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis/clusterserviceversion-operators-coreos-com-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis-clusters.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:17



## Overview

The ClusterServiceVersion (CSV) is a custom resource in the `operators.coreos.com/v1alpha1` API group that tells the Operator Lifecycle Manager (OLM) how to install and manage an operator for a given version. It is the central metadata object in OLM, describing an operator's display information, install strategy, owned/required CRDs and API services, RBAC permissions, upgrade paths, and runtime status.

## Key Concepts

- **CSV is the core OLM resource** — it declares everything OLM needs to install, display, and manage an operator version
- **Required top-level fields**: `metadata` and `spec`
- **Required spec fields**: `displayName` and `install`
- **Owned vs Required CRDs/APIServices**: `owned` lists CRDs the operator manages (implicitly required); `required` lists CRDs the operator depends on but does not own
- **Install strategy** (`spec.install`): requires a `strategy` field (typically `"deployment"`) and a `spec` containing deployments, permissions, and clusterPermissions
- **RBAC in CSV**: permissions (namespace-scoped) and clusterPermissions (cluster-scoped) are defined inside `spec.install.spec`, each referencing a serviceAccountName and RBAC PolicyRules
- **Upgrade graph fields**:
  - `replaces` — names the CSV this version replaces (must match the old CSV's `metadata.name`)
  - `skips` — names CSV(s) to skip in the upgrade graph (catalog-time only, not runtime)
- **relatedImages** — lists container images the operator needs; should use digest (SHA) references, not tags; catalog-time only
- **installModes** — declares which install mode types the CSV supports (OwnNamespace, SingleNamespace, MultiNamespace, AllNamespaces)
- **Descriptors** (spec/status/action) — structured metadata about CRD fields so OLM/console can render UI elements; use `x-descriptors` for UI hints
- **cleanup** (`spec.cleanup.enabled`) — controls cleanup behavior when the CSV is deleted
- **Status** (`status`) — represents the observed state of the CSV; may trail actual system state
- **webhookdefinitions** — declares webhooks (validating/mutating/conversion) the operator requires

## Commands and Syntax

```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: ClusterServiceVersion
metadata:
  name: my-operator.v1.2.0
spec:
  displayName: "My Operator"
  description: "Manages Foo resources"
  version: "1.2.0"
  replaces: my-operator.v1.1.0
  skips:
    - my-operator.v1.0.1
  minKubeVersion: "1.23.0"
  install:
    strategy: deployment
    spec:
      deployments:
        - name: my-operator-controller
          spec: { ... }  # standard Deployment spec
      permissions:
        - serviceAccountName: my-operator-sa
          rules:
            - apiGroups: [""]
              resources: ["configmaps", "secrets"]
              verbs: ["get", "list", "watch"]
      clusterPermissions:
        - serviceAccountName: my-operator-sa
          rules:
            - apiGroups: ["my.api.group"]
              resources: ["foos"]
              verbs: ["*"]
  installModes:
    - type: OwnNamespace
      supported: true
    - type: AllNamespaces
      supported: true
  customresourcedefinitions:
    owned:
      - name: foos.my.api.group
        version: v1
        kind: Foo
        displayName: "Foo Resource"
    required:
      - name: bars.other.group
        version: v1
        kind: Bar
  relatedImages:
    - name: operand
      image: registry.example.com/operand@sha256:abc123...
  icon:
    - base64data: "<base64-encoded-image>"
      mediatype: "image/png"
```

## Relationships

- **OLM** — the CSV is the primary input OLM uses to install/upgrade/remove operators
- **CatalogSource / OperatorHub** — CSVs are bundled in operator catalogs and displayed in OperatorHub
- **Subscription** — triggers OLM to install/upgrade a CSV from a catalog channel
- **InstallPlan** — OLM creates InstallPlans to execute CSV installs
- **CRDs** — the CSV's `owned` and `required` CRD lists drive dependency resolution
- **RBAC** — CSV embeds the full RBAC policy; OLM creates the Roles/ClusterRoles/Bindings
- **Deployments** — OLM creates and manages the operator's Deployment(s) as declared in the CSV
- **Upgrade graph** — `replaces` and `skips` fields define the DAG of operator versions within a channel

## Exam-Relevant Points

- The CSV API group is `operators.coreos.com/v1alpha1`
- Required spec fields are `displayName` and `install`; the install block requires `strategy`
- `replaces` establishes the upgrade path between CSV versions; `skips` allows skipping intermediate versions
- `relatedImages` must use digest (SHA) references, not tags — important for disconnected/air-gapped environments
- `installModes` controls whether an operator can be installed in own namespace, single namespace, multi-namespace, or all namespaces
- RBAC rules are embedded in the CSV under `spec.install.spec.permissions` (namespaced) and `spec.install.spec.clusterPermissions` (cluster-wide)
- Owned CRDs are implicitly required — if listed in `owned`, OLM ensures the CRD exists
- The `cleanup` field controls whether resources are cleaned up when a CSV is deleted
- CSV status may trail actual system state — it is eventually consistent

