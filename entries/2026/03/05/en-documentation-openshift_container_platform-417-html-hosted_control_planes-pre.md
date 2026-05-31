---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hosted_control_planes/preparing-to-deploy-hosted-control-planes
source: sources/en-documentation-openshift_container_platform-417-html-hosted_control_planes-pre.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:29

## Overview
This page covers the prerequisites, requirements, and preparation steps needed before deploying hosted control planes (HCP) on OpenShift Container Platform 4.17. It includes the support matrix for management and hosted cluster versions, sizing guidance for capacity planning, CIDR network requirements, the `hcp` CLI installation process, and procedures for distributing hosted cluster workloads and overriding resource utilization measurements.

## Key Concepts
- A **management cluster** is an OCP cluster where the HyperShift Operator runs and where hosted cluster control planes are hosted
- The hosted control plane runs as **pods in a single namespace**; worker nodes are independent of the control plane
- Management cluster requires **at least 3 worker nodes** to run the HyperShift Operator
- A **single-node OpenShift cluster is NOT supported** as a management cluster
- Mixed infrastructure (e.g., management on AWS, workers on-premise) requires **`PublicAndPrivate` publishing strategy**
- Maximum latency between management cluster and hosted clusters: **200 ms**
- HyperShift Operator is included in **multicluster engine (MCE) for Kubernetes Operator**
- A highly available hosted control plane consists of **78 pods**, requiring ~**5.5 vCPUs** and ~**19 GiB memory**
- Three **8 GiB PVs for etcd** are needed per HA hosted control plane
- Default `maxPods` of 250 limits density; setting to **500 via KubeletConfig** allows more hosted control planes per node
- Plan for ~**75 pods per HA hosted control plane**
- Resource scaling per 1000 QPS increase: **+9 vCPUs** and **+2.5 GB memory**
- Load profiles: Low (<50 QPS), Medium (1000 QPS), High (2000 QPS)
- Infrastructure can be **shared** between standalone OCP control plane and hosted control planes on a 3-node cluster (constrained environments only, low QPS workloads)

## Commands and Syntax

**Install `hcp` CLI:**
```bash
oc get ConsoleCLIDownload hcp-cli-download -o json | jq -r ".spec"
wget <hcp_cli_download_url>
tar xvzf hcp.tar.gz
chmod +x hcp
sudo mv hcp /usr/local/bin/.
hcp create cluster <platform> --help   # platforms: aws, agent, kubevirt
```

**Required CIDR ranges:**
- `v4InternalSubnet`: `100.65.0.0/16` (OVN-Kubernetes)
- `clusterNetwork`: `10.132.0.0/14` (pod network)
- `serviceNetwork`: `172.31.0.0/16`

**Override resource utilization (ConfigMap):**
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: hcp-sizing-baseline
  namespace: local-cluster
data:
  incrementalCPUUsagePer1KQPS: "9.0"
  memoryRequestPerHCP: "18"
  minimumQPSPerHCP: "50.0"
```
```bash
oc create -f <your-config-map-file.yaml>
oc delete deployment hypershift-addon-agent -n open-cluster-management-agent-addon
oc logs hypershift-addon-agent -n open-cluster-management-agent-addon
```

**Disable metric service monitoring:**
```yaml
apiVersion: addon.open-cluster-management.io/v1alpha1
kind: AddOnDeploymentConfig
metadata:
  name: hypershift-addon-deploy-config
  namespace: multicluster-engine
spec:
  customizedVariables:
  - name: disableMetrics
    value: "true"
```

**Label nodes for hosted control plane scheduling:**
```bash
oc label node <node_name> hypershift.openshift.io/control-plane=true
```

## Relationships
- **Multicluster engine (MCE) Operator** — HyperShift Operator is bundled with MCE; version alignment is critical (MCE 2.4–2.7 mapped to specific OCP versions)
- **Red Hat Advanced Cluster Management (RHACM)** — MCE is automatically installed with RHACM, or can be installed standalone from OperatorHub
- **Platforms** — Hosted control planes support AWS, bare metal, OpenShift Virtualization, IBM Power, IBM Z, and non-bare-metal agent machines (Tech Preview)
- **OVN-Kubernetes networking** — Required for the internal subnet CIDR
- **KubeletConfig** — Used to adjust `maxPods` for control-plane density
- **Bare Metal Operator / BMC** — For bare-metal deployments, HCP must reach BMCs for Redfish automation; BYO ISO is an alternative

## Exam-Relevant Points
- Management cluster needs **minimum 3 worker nodes** (single-node NOT supported)
- HA hosted control plane: **78 pods, ~5.5 vCPUs, ~19 GiB memory, 3×8 GiB etcd PVs**
- Max latency between management and hosted clusters: **200 ms**
- Mixed infrastructure requires **`PublicAndPrivate` publishing strategy**
- `hcp create cluster` supported platforms: **aws, agent, kubevirt**
- CIDR ranges: `100.65.0.0/16` (internal), `10.132.0.0/14` (pod), `172.31.0.0/16` (service)
- MCE version-to-OCP version mappings (e.g., MCE 2.7 supports management cluster 4.15–4.17, hosted clusters 4.14–4.17)
- IBM Power/Z: control plane must run on **x86_64**, node pools on Power/Z
- Default `maxPods=250` allows ~3 hosted control planes per node; increase to **500** for more density
- Sizing override uses `hcp-sizing-baseline` ConfigMap in `local-cluster` namespace
- Technology Preview features: HCP on IBM Z disconnected, custom taints/tolerations, NVIDIA GPU on OpenShift Virtualization

