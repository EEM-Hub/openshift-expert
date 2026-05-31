---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/handling-machine-configuration-for-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-han.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:25

## Overview
This page covers how machine configuration works differently in hosted control planes (HCP) compared to standalone OpenShift clusters. In HCP, the `MachineConfigPool` CR does not exist; instead, node pools manage compute nodes. Machine configurations are delivered by wrapping `MachineConfig` objects inside ConfigMaps on the management cluster and referencing them in `NodePool` resources.

## Key Concepts
- **No MachineConfigPool in HCP**: Hosted control planes replace `MachineConfigPool` with `NodePool` for managing node configuration.
- **ConfigMap wrapping pattern**: All machine configuration objects (`MachineConfig`, `KubeletConfig`, `Tuned`) must be embedded inside a ConfigMap in the management cluster's `clusters` namespace.
- **NodePool `spec.config`**: References ConfigMaps containing `MachineConfig` or `KubeletConfig` objects via `nodepool.spec.config[].name`.
- **NodePool `spec.tuningConfig`**: References ConfigMaps containing `Tuned` objects via `nodepool.spec.tuningConfig[].name` (separate field from `spec.config`).
- **Any `machineconfiguration.openshift.io` resource** can be referenced in the `nodepool.spec.config` field.
- **Node Tuning Operator** syncs `Tuned` objects from the management cluster into the hosted cluster automatically.
- **Upgrade behavior**: Node labels do not persist during upgrades unless `spec.management.upgradeType` is set to `InPlace` on the node pool.
- **SR-IOV in HCP**: The SR-IOV Operator runs pods on worker machines, not the control plane. Requires AWS.
- **NTP configuration**: Uses Butane to generate `MachineConfig` for chrony, plus `InfraEnv` CR's `additionalNTPSources` for discovery-phase NTP.

## Commands and Syntax

**Wrap a MachineConfig in a ConfigMap:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: <configmap_name>
  namespace: clusters
data:
  config: |
    apiVersion: machineconfiguration.openshift.io/v1
    kind: MachineConfig
    metadata:
      labels:
        machineconfiguration.openshift.io/role: worker
      name: <machineconfig_name>
    spec:
      config:
        ignition:
          version: 3.2.0
        storage:
          files:
          - contents:
              source: data:...
            mode: 420
            overwrite: true
            path: /example/path
```

**Reference ConfigMap in NodePool (`spec.config` for MachineConfig/KubeletConfig):**
```yaml
spec:
  config:
  - name: <configmap_name>
```

**Reference ConfigMap in NodePool (`spec.tuningConfig` for Tuned):**
```yaml
spec:
  tuningConfig:
  - name: tuned-1
```

**Verify Tuned objects in hosted cluster:**
```bash
oc --kubeconfig="$HC_KUBECONFIG" get tuned.tuned.openshift.io -n openshift-cluster-node-tuning-operator
oc --kubeconfig="$HC_KUBECONFIG" get profile.tuned.openshift.io -n openshift-cluster-node-tuning-operator
```

**Verify tuning applied on node:**
```bash
oc --kubeconfig="$HC_KUBECONFIG" debug node/nodepool-1-worker-1 -- chroot /host sysctl vm.dirty_ratio
```

**Generate MachineConfig with Butane:**
```bash
butane 99-worker-chrony.bu -o 99-worker-chrony.yaml
```

**NTP sources in InfraEnv CR:**
```yaml
apiVersion: agent-install.openshift.io/v1beta1
kind: InfraEnv
spec:
  additionalNTPSources:
  - <ntp_server>
```

## Relationships
- **NodePool** replaces **MachineConfigPool** in HCP contexts — understanding this mapping is fundamental.
- **Node Tuning Operator** works the same conceptually but the delivery mechanism differs (ConfigMap on management cluster → synced to hosted cluster).
- **Butane** is used to generate Ignition-based `MachineConfig` objects (same as standalone OCP).
- **SR-IOV Operator** deployment on HCP follows standard OLM subscription pattern but with `nodeSelector` targeting workers.
- **InfraEnv CR** (from Agent-based installer / RHACM) provides discovery-phase NTP configuration separately from runtime chrony config.
- Two distinct kubeconfigs are used: `$MGMT_KUBECONFIG` for the management cluster, `$HC_KUBECONFIG` for the hosted cluster.

## Exam-Relevant Points
- In HCP, `MachineConfigPool` **does not exist** — node pools are used instead.
- Machine configs must be wrapped in a **ConfigMap** in the `clusters` namespace on the **management cluster**.
- `spec.config` is for `MachineConfig`/`KubeletConfig`; `spec.tuningConfig` is for `Tuned` — these are **different fields** on the NodePool.
- The same ConfigMap can be referenced by **multiple node pools**.
- Node Tuning Operator appends a **hash of node pool name and namespace** to Tuned CR names to avoid collisions.
- Default TuneD profile is `openshift-node` when no custom profiles are defined.
- NTP uses UDP port **123** — must be opened for external NTP servers.
- Ignition version used is **3.2.0**.
- File mode `420` decimal = `0644` octal.

