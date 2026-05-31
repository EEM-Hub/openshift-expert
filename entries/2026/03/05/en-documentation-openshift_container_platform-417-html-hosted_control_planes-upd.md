---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/updating-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-upd.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:30

## Overview

This page covers the process of updating hosted control planes in OpenShift Container Platform 4.17, including updating both the hosted cluster control plane and its node pools. Updates are decoupled — the control plane and data plane (nodes) can be updated independently — but must adhere to the Kubernetes version skew policy to maintain cluster availability.

## Key Concepts

- **Decoupled updates**: Control plane and data plane (node pools) are updated independently via separate custom resources (`HostedCluster` CR and `NodePool` CR)
- **Update order is mandatory**: (1) Management cluster OCP, (2) multicluster engine Operator, (3) hosted cluster + node pools
- **Version skew policy**: Kubernetes version skew policy must be respected — node pool version must not surpass the hosted control plane version
- **Channel configuration**: Set `spec.channel` (e.g., `stable-4.16`) in the `HostedCluster` CR to discover available updates via `status.version.availableUpdates` and `status.version.conditionalUpdates`
- **supported-versions ConfigMap**: Created by the HyperShift Operator in the `hypershift` namespace; defines the range of OCP versions that can be deployed as hosted clusters
- **MCE version support range**: multicluster engine Operator manages hosted clusters from `n+1` to `n-2` OCP versions (where `n` is the current minor version)
- **Node pool upgrade types** (immutable after creation):
  - **Replace**: Re-provisions nodes entirely (suited for cloud); does not preserve manual changes
  - **In-place**: Updates OS directly on existing instances (suited for bare metal); can preserve manual changes but errors on cluster-managed file changes
- **NodeHealthCheck caveat**: Must manually pause `NodeHealthCheck` remediation before updating (set `pauseRequests` field) since it cannot detect CVO status in hosted control planes
- **Conditional updates**: Some updates carry risks evaluated via PromQL rules (e.g., SR-IOV operator compatibility)
- **HostedControlPlane artifacts**: CVO, CNO, Cluster Ingress Operator, Kube API server/scheduler/manager manifests, machine approver, autoscaler, ingress infrastructure

## Commands and Syntax

**View available updates (after setting channel):**
```shell
oc get -n <hosted_cluster_namespace> hostedcluster <hosted_cluster_name> -o yaml
```

**Check supported OCP versions:**
```shell
hcp version
```

**Update node pool:**
```shell
oc patch nodepool <node_pool_name> -n <hosted_cluster_namespace> \
  --type=merge \
  -p '{"spec":{"nodeDrainTimeout":"60s","release":{"image":"<openshift_release_image>"}}}'
```

**Update control plane (two-step):**
```shell
# Step 1: Annotate with force-upgrade
oc annotate hostedcluster \
  -n <hosted_cluster_namespace> <hosted_cluster_name> \
  "hypershift.openshift.io/force-upgrade-to=<openshift_release_image>" \
  --overwrite

# Step 2: Patch the release image
oc patch hostedcluster <hosted_cluster_name> -n <hosted_cluster_namespace> \
  --type=merge \
  -p '{"spec":{"release":{"image":"<openshift_release_image>"}}}'
```

**Channel configuration in HostedCluster CR:**
```yaml
spec:
  channel: stable-4.16  # must match spec.release version
```

**supported-versions ConfigMap (hypershift namespace):**
```yaml
data:
  supported-versions: '{"versions":["4.17","4.16","4.15","4.14"]}'
```

## Relationships

- **multicluster engine Operator (MCE)**: Manages hosted clusters; must be updated before hosted clusters; has its own support matrix for OCP versions
- **HyperShift Operator**: Deployed by MCE; creates `supported-versions` ConfigMap; reconciles `HostedCluster` CR for available updates; upgrading MCE minor version updates HyperShift (patch/z-stream does not)
- **Cluster Version Operator (CVO)**: Orchestrates rollout of new control plane component versions within the hosted control plane
- **NodeHealthCheck Operator**: Must be paused during updates to avoid interference
- **Kubernetes version skew policy**: Governs valid version combinations between control plane and nodes
- **Platform providers**: Bare metal required when using OpenShift Virtualization; bare metal or OpenShift Virtualization as cloud platform for hosted cluster

## Exam-Relevant Points

- **Update order**: Management cluster OCP → MCE Operator → Hosted cluster + node pools (strict sequence)
- **Node pool version cannot exceed control plane version**
- **Two node pool upgrade types**: Replace (cloud, immutable nodes) vs. In-place (bare metal, preserves state) — cannot be changed after node pool creation
- **Control plane update requires two steps**: (1) add `hypershift.openshift.io/force-upgrade-to` annotation, (2) patch `spec.release.image`
- **Node pool update requires one step**: patch `spec.release.image` on the `NodePool` CR
- **Channel must be set** in `spec.channel` to populate `status.version.availableUpdates`
- **MCE supports `n+1` to `n-2`** OCP versions
- **`supported-versions` ConfigMap** lives in the `hypershift` namespace with label `hypershift.openshift.io/supported-versions: "true"`
- **Upgrading MCE minor version** updates HyperShift Operator; upgrading MCE patch/z-stream does **not**
- **NodeHealthCheck must be manually paused** before cluster updates via `pauseRequests` field
- **`spec.Platform.type`** in the `HostedCluster` CR identifies the platform type

