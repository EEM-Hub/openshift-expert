---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/hcp-using-feature-gates
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-hcp.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:26

## Overview
This page describes how to enable feature gates in a hosted cluster (HyperShift/Hosted Control Planes) on OpenShift Container Platform 4.17. Feature gates allow enabling Technology Preview features that are not part of the default feature set, specifically the `TechPreviewNoUpgrade` feature set, by editing the `HostedCluster` custom resource.

## Key Concepts
- **Feature gates** control access to features not included in the default set; they are the mechanism for opting into Technology Preview functionality.
- **`TechPreviewNoUpgrade`** is the only feature set discussed; it is a *subset* of current Technology Preview features.
- Enabling `TechPreviewNoUpgrade` is **irreversible** — it cannot be undone and **prevents minor version updates**.
- The feature set is configured via the `HostedCluster` CR on the **hosting** (management) cluster, not on the hosted cluster directly.
- The API group for HostedCluster is `hypershift.openshift.io/v1beta1`.
- The FeatureGate cluster-scoped resource (`config.openshift.io/v1`) reflects the active feature gates on the hosted cluster.

## Commands and Syntax

**Edit the HostedCluster CR:**
```bash
oc edit hostedcluster <hosted_cluster_name> -n <hosted_cluster_namespace>
```

**HostedCluster CR snippet to enable TechPreviewNoUpgrade:**
```yaml
apiVersion: hypershift.openshift.io/v1beta1
kind: HostedCluster
metadata:
  name: <hosted_cluster_name>
  namespace: <hosted_cluster_namespace>
spec:
  configuration:
    featureGate:
      featureSet: TechPreviewNoUpgrade
```

**Verify feature gate is active:**
```bash
oc get featuregate cluster -o yaml
```

## Relationships
- **Hosted Control Planes (HyperShift):** Feature gates here are configured through the `HostedCluster` CR rather than the standalone `FeatureGate` CR used in self-managed clusters.
- **FeatureGate API (`config.openshift.io/v1`):** The cluster-scoped FeatureGate resource is used for verification on the hosted cluster side.
- **Cluster lifecycle:** Enabling `TechPreviewNoUpgrade` has direct implications for upgrade paths — it blocks minor version upgrades.

## Exam-Relevant Points
- `TechPreviewNoUpgrade` **cannot be reversed** and **blocks minor version updates** — this is a critical warning likely to be tested.
- The path in the CR is `spec.configuration.featureGate.featureSet` — note it is under `configuration`, not at the top level of `spec`.
- Feature gates on hosted clusters are set on the **management cluster's** `HostedCluster` CR, not by SSH-ing into the hosted cluster or editing its FeatureGate resource directly.
- Verification uses `oc get featuregate cluster -o yaml` run against the **hosted** cluster.
- Red Hat explicitly warns: do **not** enable this on production clusters — only use on test clusters.

