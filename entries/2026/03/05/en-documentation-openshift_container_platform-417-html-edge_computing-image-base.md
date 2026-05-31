---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/image-based-installation-for-single-node-openshift
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-image-base.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:02

## Overview
Image-based installation (IBI) is a two-phase approach to deploying single-node OpenShift (SNO) clusters at the far edge of the network. It separates **installation** (preinstalling hosts at a central site using a seed image embedded in a live ISO) from **deployment** (shipping preinstalled hosts to remote sites and reconfiguring them in minutes using a configuration ISO). This dramatically reduces deployment time, especially in disconnected, low-bandwidth, high-latency environments typical of telecommunications and distributed infrastructure.

## Key Concepts
- **Seed image**: An OCI container image generated from a dedicated seed cluster using the Lifecycle Agent; encapsulates a configured SNO instance
- **Seed cluster**: A dedicated SNO cluster matching the target hardware/configuration, used solely to produce the seed image
- **Lifecycle Agent**: Operator that generates the seed image from the seed cluster; installed in the `openshift-lifecycle-agent` namespace
- **Image Based Install (IBI) Operator**: Creates configuration ISOs from hub cluster resources for managed deployments at scale (one config ISO per host)
- **`openshift-install` program**: Creates both the live installation ISO (with embedded seed image URL) and the configuration ISO
- **Two deployment methods**:
  - **Manual** (`openshift-install` only): For individual SNO clusters — manually create live ISO and config ISO
  - **IBI Operator** (with RHACM/MCE): For managed fleets — hub-and-spoke architecture scales config ISO creation
- **Hub-and-spoke model**: Hub cluster (RHACM) manages spoke clusters; site-specific config resources defined on hub; IBI Operator boots preinstalled hosts with config ISO
- **Shared `/var/lib/containers` partition**: Required on the seed cluster; must be a dedicated partition (minimum 500 GB) shared between ostree stateroots for precaching images
- **`clusterNetwork` and `serviceNetwork`** settings from the seed cluster are baked into the seed image and **cannot be changed** later
- **Dual-stack networking is not supported** for IBI in this release
- **Proxy, FIPS, disconnected registry**: Must match between seed and target clusters in terms of being enabled/disabled (specific values can differ)
- **CPU topology** (architecture, core count, tuned performance config) must match between seed and target clusters

## Commands and Syntax

**Install Lifecycle Agent (CLI):**
```yaml
# 1. Create Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-lifecycle-agent
  annotations:
    workload.openshift.io/allowed: management
```
```yaml
# 2. Create OperatorGroup
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-lifecycle-agent
  namespace: openshift-lifecycle-agent
spec:
  targetNamespaces:
  - openshift-lifecycle-agent
```
```yaml
# 3. Create Subscription
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-lifecycle-agent-subscription
  namespace: openshift-lifecycle-agent
spec:
  channel: "stable"
  name: lifecycle-agent
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```

**Verify installation:**
```bash
oc get csv -n openshift-lifecycle-agent
oc get deploy -n openshift-lifecycle-agent
```

**Generate seed image (SeedGenerator CR):**
```yaml
apiVersion: lca.openshift.io/v1
kind: SeedGenerator
metadata:
  name: seedimage
spec:
  seedImage: <seed_container_image_url>
```

**Shared container partition (MachineConfig):**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: master
  name: 98-var-lib-containers-partitioned
spec:
  config:
    ignition:
      version: 3.2.0
    storage:
      disks:
        - device: /dev/disk/by-path/pci-<root_disk>
          partitions:
            - label: var-lib-containers
              startMiB: <start>
              sizeMiB: <size>  # minimum 500 GB
      filesystems:
        - device: /dev/disk/by-partlabel/var-lib-containers
          format: xfs
          mountOptions: [defaults, prjquota]
          path: /var/lib/containers
          wipeFilesystem: true
```

**Deployment config manifests (for `openshift-install`):**
- `install-config.yaml` — installation manifest
- `image-based-config.yaml` — image-based deployment manifest

## Relationships
- **Lifecycle Agent** relates to **image-based upgrade** (IBU) for SNO — same operator, different use case (install vs. upgrade)
- **RHACM / MCE** hub-and-spoke architecture is the management layer for fleet-scale IBI deployments
- **SiteConfig operator** integrates IBI with **GitOps ZTP** for managed cluster deployment
- **MachineConfig** is used for the shared container partition — connects to MCO (Machine Config Operator) concepts
- **RHCOS** is the underlying OS installed to disk during the live installation ISO boot
- **RAN DU profile** has specific seed image inclusion/exclusion rules (e.g., PerformanceProfile yes, StorageLV no)
- **OADP Operator** is a required Day 2 operator in the seed image
- **LSO/LVMS storage** configurations must NOT be included in the seed image

## Exam-Relevant Points
- IBI separates installation (central site) from deployment (remote site) — two distinct phases
- The seed image is an **OCI container image**, not a disk image
- **Minimum 500 GB** partition required for `/var/lib/containers` shared between ostree stateroots
- `clusterNetwork` and `serviceNetwork` from the seed cluster **persist and cannot be changed** after seed image creation
- Seed and target clusters must match on: CPU topology, IP version, disconnected registry (yes/no), FIPS config, proxy (enabled/disabled)
- **Dual-stack networking is not supported** for IBI
- The `clusterversion` `creationTimestamp` reflects the **seed cluster** creation date, not the deployed cluster date; use the `Node` resource `creationTimestamp` for actual deployment date
- Disable all optional RHACM add-ons **before** generating the seed image
- If seed cluster uses a proxy, target must also use a proxy (but they don't need to match)
- MTU set in seed cluster must match MTU in static network config of the configuration ISO
- Minimum software versions: managed cluster 4.17, hub cluster 4.16, RHACM 2.12, LCA 4.16+, IBI Operator 4.17, `openshift-install` 4.17
- The shared container partition MachineConfig **must be applied at installation time** of the seed cluster

