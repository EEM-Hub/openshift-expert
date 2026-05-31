---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-sno-additional-worker-node
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-sno-ad.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:09

## Overview
This page describes how to expand single-node OpenShift (SNO) clusters by adding worker nodes using GitOps Zero Touch Provisioning (ZTP). The original SNO node retains its control plane role, and adding workers requires no downtime. The feature is **Technology Preview** in OCP 4.17. It covers DU profile application, PTP/SR-IOV daemon selector compatibility, policy creation via PolicyGenerator or PolicyGenTemplate CRs, and the step-by-step node addition procedure.

## Key Concepts
- **SNO expansion**: Adding worker nodes to a single-node OpenShift cluster; the original node keeps the control plane role
- **Technology Preview**: This feature is not supported under production SLAs
- **No downtime** required when adding worker nodes
- **No hard limit** on worker node count, but CPU reservations on the control plane must be re-evaluated
- **Workload partitioning**: If needed on workers, policies must be deployed and remediated on the hub cluster **before** installing the worker node; otherwise requires manual drain and pod deletion
- **DU profile configuration** on worker nodes is treated as an **upgrade flow** — requires updating policies and creating a `ClusterGroupUpgrade` CR
- **PTP and SR-IOV daemon selectors**: Deployments using ZTP plugin v4.11 or earlier may have daemon selectors set to `master` only, which prevents daemons from running on workers — must be changed to `worker`
- **Changing `daemonNodeSelector`** causes temporary PTP sync loss and SR-IOV connectivity loss
- **`complianceType: mustonlyhave`** is used when overriding PTP/SR-IOV daemon selectors in group policy
- **DNS requirement**: `api-int.<cluster_name>.<base_domain>` must resolve for the cluster

## Commands and Syntax

**Check PTP daemon node selector:**
```bash
oc get ptpoperatorconfig/default -n openshift-ptp -ojsonpath='{.spec}' | jq
```

**Check SR-IOV daemon node selector:**
```bash
oc get sriovoperatorconfig/default -n openshift-sriov-network-operator -ojsonpath='{.spec}' | jq
```

**Fix daemon selectors in group policy (YAML patch):**
```yaml
- fileName: PtpOperatorConfig.yaml
  policyName: "config-policy"
  complianceType: mustonlyhave
  spec:
    daemonNodeSelector:
      node-role.kubernetes.io/worker: ""
- fileName: SriovOperatorConfig.yaml
  policyName: "config-policy"
  complianceType: mustonlyhave
  spec:
    configDaemonNodeSelector:
      node-role.kubernetes.io/worker: ""
```

**Remediate policies with TALM (ClusterGroupUpgrade CR):**
```yaml
apiVersion: ran.openshift.io/v1alpha1
kind: ClusterGroupUpgrade
metadata:
  name: example-sno-worker-policies
  namespace: default
spec:
  backup: false
  clusters:
  - example-sno
  enable: true
  managedPolicies:
  - group-du-sno-config-policy
  - example-sno-workers-config-policy
  - example-sno-config-policy
  preCaching: false
  remediationStrategy:
    maxConcurrency: 1
```

**Add worker node in SiteConfig (key fields):**
```yaml
nodes:
- hostName: "example-node2.example.com"
  role: "worker"
  bmcAddress: "idrac-virtualmedia+https://..."
  bmcCredentialsName:
    name: "example-node2-bmh-secret"
  bootMACAddress: "AA:BB:CC:DD:EE:11"
  bootMode: "UEFI"
```

**Worker policy key constraints:**
- `machineconfiguration.openshift.io/role: worker` label on MachineConfig
- `mcp: "worker"` in PolicyGenTemplate
- `cpu.isolated` and `cpu.reserved` must match hardware
- `cmdline_crash` nohz_full CPU set must match `cpu.isolated`

## Relationships
- **GitOps ZTP pipeline**: Uses ArgoCD `policies` application with `ztp-site-generate` container image
- **RHACM (ACM)**: Hub cluster management; PolicyGenerator and PolicyGenTemplate are ACM policy constructs
- **TALM (Topology Aware Lifecycle Manager)**: Orchestrates policy remediation via `ClusterGroupUpgrade` CR
- **MachineConfig / MCP**: Worker MachineConfig objects target the `worker` machine config pool
- **PerformanceProfile**: Configures CPU isolation, hugepages, real-time kernel for workers
- **TunedPerformancePatch**: Tuned profile for performance tuning; must reference the PerformanceProfile
- **PTP Operator / SR-IOV Operator**: Require daemon selector changes when expanding SNO
- **Central Infrastructure Management (CIM)**: Must be configured in RHACM for bare-metal provisioning
- **vDU reference configuration**: Related topic for SNO clusters tuned for virtual Distributed Unit deployments

## Exam-Relevant Points
- Adding workers to SNO requires **no downtime** and the original node **keeps the control plane role**
- This is a **Technology Preview** feature (not production-supported)
- Workload partitioning manifests must be applied **before** worker installation; doing it after requires manual drain
- ZTP plugin v4.11 or earlier sets PTP/SR-IOV daemon selectors to `master` — must change to `worker` for expanded clusters
- Changing daemon selectors causes **temporary PTP and SR-IOV disruption**
- `ClusterGroupUpgrade` CR is used to remediate policies to spoke clusters
- Two policy mechanisms: **PolicyGenerator** (newer/ACM) and **PolicyGenTemplate** (older/RAN)
- `cmdline_crash` nohz_full value must match `cpu.isolated` in the PerformanceProfile
- DNS must resolve `api-int.<cluster_name>.<base_domain>` for worker node addition
- Prerequisites: RHACM 2.6+, OCP 4.11+, TALM, Red Hat OpenShift GitOps, ZTP container image 4.12+

