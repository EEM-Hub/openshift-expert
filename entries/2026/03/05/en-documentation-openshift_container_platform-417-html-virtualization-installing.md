---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/installing
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-installing.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:17

## Overview
This page covers the prerequisites, requirements, and procedures for installing OpenShift Virtualization on an OpenShift Container Platform 4.17 cluster. It details supported platforms, hardware requirements, resource overhead calculations, live migration prerequisites, and step-by-step installation via both the web console and CLI.

## Key Concepts
- **OpenShift Virtualization** is an add-on to OCP that adds VM workload capabilities to the cluster
- Installs into the mandatory `openshift-cnv` namespace — installing to any other namespace causes failure
- The operator is called **kubevirt-hyperconverged** and is installed via OLM from the `redhat-operators` catalog
- After the Operator installs, you must create a **HyperConverged** custom resource to deploy the platform
- **Cannot run on single-stack IPv6 clusters**
- RHEL worker nodes are **not supported** — only RHCOS workers
- Single-node OpenShift (SNO) does not support live migration, HA, pod disruption, or eviction strategies
- A **default storage class** must be created; annotation `storageclass.kubevirt.io/is-default-virt-class: "true"` marks a class as the virtualization default
- If both OCP and OpenShift Virtualization default storage classes exist, the **virtualization class takes precedence** for VM disks
- **ReadWriteMany (RWX)** access mode and **Block** volume mode are strongly recommended for VM disks
- VMs with RWO storage or passthrough devices (GPUs) **cannot live migrate** — set `evictionStrategy: None`
- ODF deployments require a **dedicated storage class for Windows VM disks**

## Commands and Syntax

**CLI Installation — create Namespace, OperatorGroup, and Subscription:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-cnv
  labels:
    openshift.io/cluster-monitoring: "true"
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: kubevirt-hyperconverged-group
  namespace: openshift-cnv
spec:
  targetNamespaces:
    - openshift-cnv
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: hco-operatorhub
  namespace: openshift-cnv
spec:
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  name: kubevirt-hyperconverged
  startingCSV: kubevirt-hyperconverged-operator.v4.17.33
  channel: "stable"
```

```bash
oc apply -f <filename>.yaml
oc get csv -n openshift-cnv   # Verify installation
```

**VM Memory Overhead Formula:**
```
Memory overhead per VM ≈ (0.002 × requested memory)
  + 218 MiB
  + 8 MiB × (number of vCPUs)
  + 16 MiB × (number of graphics devices)
  + (additional: 1 GiB per SR-IOV/GPU, 256 MiB for SEV, 53 MiB for TPM)
```

**Live Migration Spare Memory Calculation:**
```
(Max nodes draining in parallel) × (Highest total VM memory request across nodes)
```

## Relationships
- **OLM / OperatorHub**: Installation depends on Operator Lifecycle Manager; disconnected environments need OLM configured for restricted networks
- **Storage**: Integrates with ODF (Ceph RBD preferred over CephFS), CSI providers, and `VolumeSnapshotClass` for snapshot support
- **Networking**: Live migration benefits from a dedicated Multus network; AWS environments cannot use SR-IOV or bridge CNI (use OVN-Kubernetes secondary overlay instead)
- **Node Health / HA**: Connects to MachineHealthCheck (IPI), Node Health Check Operator, and Self Node Remediation Operator for automated HA
- **Run Strategies**: Determine VM behavior when nodes fail — linked to eviction strategy and HA configuration
- **ROSA Classic**: Supported with the same requirements as AWS bare-metal clusters

## Exam-Relevant Points
- Namespace must be `openshift-cnv` — no other namespace is supported
- Subscription channel must be `stable` to match OCP version compatibility
- **Supported platforms**: on-prem bare metal, AWS bare metal (`c5n.metal`), IBM Cloud Bare Metal (Tech Preview only); other cloud bare metal is **not supported**
- CPU requirements: x86-64-v2, Intel VT / AMD-V enabled, NX flag enabled
- Worker nodes must run **RHCOS** (not RHEL)
- RWX + Block volume mode = best practice for VM disks
- Default parallel migration limit is **5**
- Resource overhead: ~150 MiB per infra node, ~360 MiB per worker node, 2179 MiB total across infra nodes, ~4 cores for infra, ~2 cores per worker + VM overhead, ~10 GiB storage per node
- SNO limitations: no live migration, no HA, no pod disruption budgets, no eviction strategies
- Web console install: Operators → OperatorHub → filter "Virtualization" → select with **Red Hat** source label → Install → Create HyperConverged
- Automatic approval strategy is **highly recommended**; Manual risks making the cluster unsupported if updates are missed
- On AWS: VMs exposed via `NodePort` or `LoadBalancer` services; LoadBalancer is preferred (auto-managed by OCP)
- EBS gp3 does **not** support live migration or cloning; EFS does **not** support cloning or snapshots

