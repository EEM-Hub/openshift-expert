---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/installation_overview/cluster-capabilities
source: sources/en-documentation-openshift_container_platform-417-html-installation_overview-clu.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:41

## Overview
Cluster capabilities are optional components in OpenShift Container Platform that administrators can enable or disable prior to or after installation. They are configured via the `install-config.yaml` file using `baselineCapabilitySet` and `additionalEnabledCapabilities` parameters. Once a capability is enabled, it **cannot be disabled**. Each capability corresponds to one or more Cluster Operators that provide specific platform functionality.

## Key Concepts

- **Cluster capabilities** — optional components that can be selectively enabled/disabled to control cluster functionality and resource footprint
- **baselineCapabilitySet** — defines a baseline group of capabilities; valid values are `None`, `vCurrent`, or `v4.x` (e.g., `v4.11` through `v4.17`)
- **additionalEnabledCapabilities** — a list of capabilities to enable on top of the baseline set
- **vCurrent** (default) — automatically includes all capabilities, including new ones added in future releases
- **None** — disables all optional capabilities; useful for fine-tuning via `additionalEnabledCapabilities`
- **Capabilities are one-way** — once enabled, they cannot be disabled
- **Capability dependencies exist**: `baremetal` depends on `MachineAPI`; `marketplace` depends on `OperatorLifecycleManager`
- **Ingress Capability** is enabled by default and **must** be enabled — installation fails without it
- Users who customize capabilities must **manually maintain** their `install-config.yaml` as new OCP versions may introduce new capability handles

## The 16 Optional Capabilities (OCP 4.17)

| Capability | Operator / Feature | Key Detail |
|---|---|---|
| `baremetal` | Cluster Baremetal Operator | Required for IPI bare-metal; depends on `MachineAPI` |
| `Build` | Build API | Manages `Build`, `BuildConfig`, and `builder` service account |
| `CloudControllerManager` | Cloud Controller Manager Operator | Can only be disabled on `Baremetal`, `None`, or `External` (with `cloudControllerManager: None`) platforms |
| `CloudCredential` | Cloud Credential Operator (CCO) | Currently only disableable on bare-metal clusters |
| `ImageRegistry` | Cluster Image Registry Operator | Disabling prevents auto-generation of image pull secrets per service account |
| `Storage` | Cluster Storage Operator | Provides default `storageclass` and CSI drivers |
| `Console` | Console Operator | Installs/maintains the OCP web console |
| `CSISnapshot` | CSI Snapshot Controller Operator | Manages `VolumeSnapshot` CRD lifecycle |
| `DeploymentConfig` | DeploymentConfig API | Manages `DeploymentConfig` resources and `deployer` service account |
| `Ingress` | Ingress Operator | **Must be enabled** — cluster install fails without it; manages the OCP router |
| `Insights` | Insights Operator | Sends config data to Red Hat for proactive recommendations; complements Telemetry |
| `MachineAPI` | machine-api-operator, cluster-autoscaler-operator, cluster-control-plane-machine-set-operator | Only disableable with UPI; handles all machine management |
| `marketplace` | Marketplace Operator | Creates `openshift-marketplace` namespace for OLM catalogs; depends on `OperatorLifecycleManager` |
| `NodeTuning` | Node Tuning Operator | Orchestrates TuneD daemon and Performance Profile controller; disabling limits scalability at 900+ nodes/routes |
| `openshift-samples` | Cluster Samples Operator | Manages sample image streams and templates in `openshift` namespace |
| `OperatorLifecycleManager` | OLM | Required for `ClusterServiceVersion`, `CatalogSource`, `Subscription`, `InstallPlan`, `OperatorGroup` APIs |

## Commands and Syntax

**Configuration in install-config.yaml:**
```yaml
capabilities:
  baselineCapabilitySet: v4.11
  additionalEnabledCapabilities:
  - CSISnapshot
  - Console
  - Storage
```

**View cluster capabilities:**
```bash
oc get clusterversion version -o jsonpath='{.spec.capabilities}'
oc get clusterversion version -o jsonpath='{.status.capabilities}'
```

**Enable capabilities post-install:**
```bash
oc patch clusterversion/version --type merge -p '{"spec":{"capabilities":{"additionalEnabledCapabilities":["ImageRegistry"]}}}'
```

**View Ingress Operator deployment:**
```bash
oc get deployment -n openshift-ingress
```

**View cluster network mode (affects Ingress Controller):**
```bash
oc get network/cluster -o jsonpath='{.status.clusterNetwork[*]}'
```

## Relationships

- **install-config.yaml** — capabilities are configured here during installation
- **Cluster Version Operator (CVO)** — installs and manages capability Operators
- **OLM** — the `OperatorLifecycleManager` capability is a prerequisite for `marketplace`
- **MachineAPI** — prerequisite for `baremetal` capability
- **Ingress Operator** — uses `clusterNetwork` CIDR to determine IPv4/IPv6/dual-stack mode
- **Telemetry** — complemented by the `Insights` capability
- **CSI drivers** — installed by `Storage` capability
- **Image pull secrets** — generated per service account only when `ImageRegistry` is enabled

## Exam-Relevant Points

1. **Capabilities cannot be disabled once enabled** — this is a one-way operation
2. **Default `baselineCapabilitySet` is `vCurrent`**, which enables all capabilities
3. **Ingress capability must always be enabled** — installation fails without it
4. **Dependency chains**: `baremetal` → `MachineAPI`; `marketplace` → `OperatorLifecycleManager`
5. **`CloudControllerManager` can only be disabled** on `Baremetal`, `None`, or specific `External` platforms
6. **`CloudCredential` can only be disabled** on bare-metal clusters
7. **`MachineAPI` can only be disabled** with user-provisioned infrastructure (UPI)
8. **Disabling `ImageRegistry`** stops automatic image pull secret generation for service accounts
9. **Disabling `Storage`** removes the default `storageclass` and all CSI drivers
10. **Disabling `NodeTuning`** can limit scalability beyond 900 nodes or 900 routes
11. **Disabling `marketplace`** removes the `openshift-marketplace` namespace, but catalogs can be manually configured
12. **v4.11 baseline** includes only: `baremetal`, `MachineAPI`, `marketplace`, `openshift-samples`
13. **v4.12 added**: `Console`, `Insights`, `Storage`, `CSISnapshot`
14. **v4.13 added**: `NodeTuning`
15. **v4.14 added**: `ImageRegistry`, `Build`, `DeploymentConfig`
16. **v4.15 added**: `OperatorLifecycleManager`, `CloudCredential`
17. **v4.16/v4.17 added**: `CloudControllerManager`

