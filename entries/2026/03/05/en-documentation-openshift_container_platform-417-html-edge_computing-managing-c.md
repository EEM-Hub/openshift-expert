---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/managing-cluster-policies-with-policygentemplate-resources
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-managing-c.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:03

## Overview
PolicyGenTemplate (PGT) is a custom resource definition used in GitOps Zero Touch Provisioning (ZTP) to generate RHACM Policy CRs that configure managed OpenShift clusters at scale. It defines which configuration CRs to include, how to bundle them into policies, and how to bind policies to clusters via label rules. **PolicyGenTemplate is deprecated** in favor of RHACM `PolicyGenerator` CRs.

## Key Concepts
- **PolicyGenTemplate CRD** tells the `PolicyGen` generator what CRs to include, how to group them into policies (via `policyName`), and what overlay content to apply
- **Policy hierarchy**: common (all clusters) → group (cluster type) → site (individual cluster) — mirrors the ZTP reference architecture
- **`bindingRules`**: label selectors that bind generated policies to matching managed clusters; must correspond to labels in the `SiteConfig` CR
- **`sourceFiles`**: list of source CR YAML files bundled into policies; CRs sharing the same `policyName` are combined into a single Policy CR
- **`mcp` field**: specifies the MachineConfigPool (e.g., `"master"`) for the policy target
- **Generated policy naming**: `<PGT-name>-<policyName>` (e.g., `group-du-sno-config-policy`)
- **Overlay content**: metadata and spec fields in the PGT override values in the source CR templates
- **TALM (Topology Aware Lifecycle Manager)**: applies policies in wave order after cluster installation completes; creates a `ClusterGroupUpgrade` CR automatically
- **`ztp-done` label**: added to a cluster when all policies become Compliant, signaling ZTP completion
- **Deprecation**: PGT is being replaced by `PolicyGenerator` CRs in RHACM

## Commands and Syntax

**PolicyGenTemplate CR structure:**
```yaml
apiVersion: ran.openshift.io/v1
kind: PolicyGenTemplate
metadata:
  name: "common-latest"
  namespace: "ztp-common"
spec:
  bindingRules:
    common: "true"
    du-profile: "latest"
  mcp: "master"            # optional, sets MachineConfigPool
  sourceFiles:
    - fileName: SriovSubscription.yaml
      policyName: "subscriptions-policy"
    - fileName: DefaultCatsrc.yaml
      policyName: "config-policy"
      metadata:              # overlay fields
        name: redhat-operators-disconnected
      spec:
        displayName: disconnected-redhat-operators
        image: registry.example.com:5000/...
```

**Monitor policy deployment:**
```bash
export CLUSTER=<clusterName>
oc get clustergroupupgrades -n ztp-install $CLUSTER -o jsonpath='{.status.conditions[-1:]}' | jq
oc get policies -n $CLUSTER
```

**Policy compliance states**: `Compliant` / `NonCompliant`; remediation action is `inform` (report only) or `enforce` (auto-remediate).

## Relationships
- **SiteConfig CR**: defines cluster installation; labels here must match PGT `bindingRules`; `MachineConfig` CRs should go in SiteConfig as `extraManifests` for faster install
- **RHACM (ACM)**: PGT generates RHACM `Policy` and `ConfigurationPolicy` CRs; uses placement bindings/rules
- **ArgoCD/GitOps**: PGT CRs are stored in Git; ArgoCD detects changes and syncs policies to the hub cluster
- **TALM**: orchestrates policy application order using `ran.openshift.io/ztp-deploy-wave` annotations
- **PolicyGenerator**: the successor to PGT, offering equivalent and improved functionality
- **Operators managed**: SR-IOV, PTP, Cluster Logging, Local Storage (typical RAN DU stack)
- **`ztp-site-generate` container**: source of reference PGT CRs and source-crs templates

## Exam-Relevant Points
- **PGT is deprecated** — replacement is RHACM `PolicyGenerator` CRs
- Policy naming convention: `<PGT-metadata.name>-<policyName>` from sourceFiles
- `bindingRules` labels must match labels in `SiteConfig` CR — mismatch means policies won't apply
- **Best practice**: minimize number of policies to reduce hub cluster CPU load; group CRs under the same `policyName`
- **Best practice**: use a single `CatalogSource` in disconnected environments
- **Best practice**: put `MachineConfig` CRs in `SiteConfig` `extraManifests` (applied at install time, not post-install)
- **Best practice**: explicitly set `channel` in PGT to prevent unintended operator upgrades
- `Namespace` CR must NOT be in the same file as `PolicyGenTemplate` CR
- PGT CRs go in `kustomization.yaml` under `generators` section
- Reference PGT variants: SNO (`group-du-sno`), 3-node compact (`group-du-3node`), standard (`group-du-standard`)
- When all policies are Compliant, the `ztp-done` label is applied to the cluster, signaling completion
- TALM creates `ClusterGroupUpgrade` CR automatically and applies policies in `ztp-deploy-wave` order

