---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/kubeletconfig-machineconfiguration-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-kubeletconfi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:02



## Overview

The KubeletConfig custom resource (`machineconfiguration.openshift.io/v1`) allows administrators to customize Kubelet configuration on OpenShift cluster nodes. It is a cluster-scoped resource that targets specific MachineConfigPools via label selectors, enabling per-pool Kubelet tuning. It is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **KubeletConfig** is an OpenShift-specific CRD that wraps upstream Kubernetes kubelet configuration fields and applies them to nodes via the Machine Config Operator
- The `spec.kubeletConfig` field accepts upstream Kubernetes kubelet configuration parameters — validation is handled by the kubelet itself, not by the OpenShift API; invalid values can render nodes unusable
- **machineConfigPoolSelector** determines which MachineConfigPools the configuration applies to; a nil selector results in no pools being selected
- **autoSizingReserved** (boolean) controls automatic sizing of system-reserved resources
- **tlsSecurityProfile** configures TLS settings for the kubelet; defaults to the cluster-wide setting from `apiservers.config.openshift.io/cluster`
  - Only **Old** and **Intermediate** profiles are supported; maximum `minTLSVersion` is `VersionTLS12`
  - Modern profile is not yet supported
- **Status conditions** report the observed state and reconciliation status of the KubeletConfig

## Commands and Syntax

```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: example-kubelet-config
spec:
  machineConfigPoolSelector:
    matchLabels:
      pools.operator.machineconfiguration.openshift.io/worker: ""
  kubeletConfig:
    # upstream kubelet config fields go here
  tlsSecurityProfile:
    type: Intermediate
```

**API Endpoints:**
- `GET/POST/DELETE /apis/machineconfiguration.openshift.io/v1/kubeletconfigs` — list, create, delete collection
- `GET/PUT/PATCH/DELETE /apis/machineconfiguration.openshift.io/v1/kubeletconfigs/{name}` — CRUD on specific resource
- `GET/PUT/PATCH /apis/machineconfiguration.openshift.io/v1/kubeletconfigs/{name}/status` — status subresource

## Relationships

- **MachineConfigPool**: KubeletConfig targets pools via `machineConfigPoolSelector`; changes trigger a rolling update of nodes in the matched pool
- **Machine Config Operator (MCO)**: Reconciles KubeletConfig resources into rendered MachineConfigs applied to nodes
- **apiservers.config.openshift.io/cluster**: Provides the default TLS security profile when `tlsSecurityProfile` is unset
- **Upstream Kubernetes Kubelet**: The `kubeletConfig` field maps directly to upstream kubelet configuration parameters

## Exam-Relevant Points

- A **nil machineConfigPoolSelector** selects **no pools** — you must explicitly set it for the config to take effect
- Only **Old** and **Intermediate** TLS profiles are supported; **Modern is not supported**; max `minTLSVersion` is **VersionTLS12**
- Invalid kubelet configuration values are **not validated by the OpenShift API** — they are passed through to the kubelet and can make nodes unusable
- KubeletConfig is cluster-scoped (no namespace) and belongs to the `machineconfiguration.openshift.io/v1` API group
- The `spec` field is required; `status` is managed by the controller
- `matchExpressions` operators: **In, NotIn, Exists, DoesNotExist**; requirements within a selector are ANDed

