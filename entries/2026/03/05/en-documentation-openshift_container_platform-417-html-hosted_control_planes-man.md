---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/manually-importing-a-hosted-cluster
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-man.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:28

## Overview
This page covers how hosted clusters are imported into multicluster engine (MCE) Operator in OpenShift Container Platform 4.17. By default, hosted clusters are automatically imported once the hosted control plane becomes available. The page explains limitations of this automatic import, how to manually import hosted clusters (via console or CLI for AWS), and how to disable automatic import.

## Key Concepts
- **Automatic import**: Hosted clusters are automatically imported into the local MCE Operator when the hosted control plane becomes available — unlike standalone OCP or third-party clusters.
- **Hosted mode agents**: Hosted clusters run some agents in "hosted mode" so they don't consume resources on the management cluster.
- **ManagedCluster resource**: The Kubernetes custom resource (from `cluster.open-cluster-management.io/v1`) that represents an imported cluster in the MCE/RHACM hub.
- **KlusterletAddonConfig**: Required only when RHACM is installed (not for MCE-only); enables add-ons like application manager, cert policy controller, IAM policy controller, and policy controller on the imported cluster.
- **Klusterlet deploy mode `Hosted`**: The annotation `import.open-cluster-management.io/klusterlet-deploy-mode: Hosted` differentiates hosted cluster imports from regular imports.
- **Import limitation**: When a hosted cluster is imported into a remote RHACM hub (not local MCE), updates to the hosted cluster must still be done via the local MCE where the cluster is hosted — not through the remote RHACM hub.

## Commands and Syntax

**Manually import a hosted cluster on AWS — create ManagedCluster:**
```yaml
apiVersion: cluster.open-cluster-management.io/v1
kind: ManagedCluster
metadata:
  annotations:
    import.open-cluster-management.io/hosting-cluster-name: local-cluster
    import.open-cluster-management.io/klusterlet-deploy-mode: Hosted
    open-cluster-management/created-via: hypershift
  labels:
    cloud: auto-detect
    cluster.open-cluster-management.io/clusterset: default
    name: <hosted_cluster_name>
    vendor: OpenShift
  name: <hosted_cluster_name>
spec:
  hubAcceptsClient: true
  leaseDurationSeconds: 60
```

**KlusterletAddonConfig (RHACM only):**
```yaml
apiVersion: agent.open-cluster-management.io/v1
kind: KlusterletAddonConfig
metadata:
  name: <hosted_cluster_name>
  namespace: <hosted_cluster_namespace>
spec:
  clusterName: <hosted_cluster_name>
  clusterNamespace: <hosted_cluster_namespace>
  clusterLabels:
    cloud: auto-detect
    vendor: auto-detect
  applicationManager:
    enabled: true
  certPolicyController:
    enabled: true
  iamPolicyController:
    enabled: true
  policyController:
    enabled: true
  searchCollector:
    enabled: false
```

**Disable automatic import — edit AddonDeploymentConfig:**
```bash
oc edit addondeploymentconfig hypershift-addon-deploy-config \
  -n multicluster-engine
```
Add `autoImportDisabled: "true"` under `spec.customizedVariables`.

**Check import status:**
```bash
oc get managedcluster <hosted_cluster_name>
```

## Relationships
- **Hosted control planes (HyperShift)**: This is part of the broader hosted control planes feature; importing is the step that registers a hosted cluster with the management layer.
- **Multicluster engine (MCE) Operator**: The component that manages the import and lifecycle of hosted clusters.
- **Red Hat Advanced Cluster Management (RHACM)**: Extends MCE; enables importing hosted clusters into a remote hub and adds policy/add-on capabilities via KlusterletAddonConfig.
- **HostedCluster resource**: Used on the management cluster to update node pools and control planes of imported hosted clusters.
- **AddonDeploymentConfig**: Controls hypershift-addon behavior including auto-import settings and hosted cluster capacity thresholds (`hcMaxNumber`, `hcThresholdNumber`).

## Exam-Relevant Points
- Hosted clusters are **automatically imported** into the local MCE Operator — this is the default behavior and differs from standalone clusters.
- The annotation `klusterlet-deploy-mode: Hosted` is required when manually importing a hosted cluster.
- `KlusterletAddonConfig` is only needed when **RHACM is installed**, not for MCE-only deployments.
- Updates to hosted clusters imported into a remote RHACM hub **must be done on the local MCE** — not through the remote hub.
- Disabling auto-import uses the `autoImportDisabled` variable in the `hypershift-addon-deploy-config` AddonDeploymentConfig in the `multicluster-engine` namespace.
- Previously imported clusters are **not affected** when auto-import is disabled.
- `hubAcceptsClient: true` and `leaseDurationSeconds: 60` are required spec fields on the ManagedCluster resource.
- The cluster must be in an **upgradable state** (control plane available) for import to work from the console.

