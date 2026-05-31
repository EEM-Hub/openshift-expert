---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/networking_operators/sr-iov-operator
source: sources/en-documentation-openshift_container_platform-417-html-networking_operators-sr-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:48

## Overview

The SR-IOV (Single Root I/O Virtualization) Network Operator manages SR-IOV network devices and network attachments in OpenShift Container Platform clusters. It provides centralized configuration and lifecycle management of SR-IOV resources, including device discovery, virtual function configuration, and automatic network resource injection into pods. The Operator deploys into the `openshift-sriov-network-operator` namespace and requires bare-metal hardware with SR-IOV capable NICs.

## Key Concepts

- **SR-IOV** enables a single physical NIC to present multiple virtual functions (VFs) to the OS, each usable as an independent network interface by pods
- **SriovOperatorConfig** CR controls global Operator behavior; must be named `default` in namespace `openshift-sriov-network-operator`
- **Network Resources Injector** — a Dynamic Admission Controller that automatically mutates pod specs to add SR-IOV resource requests and Downward API volumes; runs as a DaemonSet on control plane nodes
- **Operator Admission Controller Webhook** — validates and mutates `SriovNetworkNodePolicy` CRs (sets defaults for `priority` and `deviceType`); runs as a DaemonSet on control plane nodes
- **SR-IOV Network Config Daemon** — discovers and configures SR-IOV devices on nodes; deployed to all compute nodes by default, customizable via `configDaemonNodeSelector`
- **Node draining** is performed before every policy change by default; must be disabled (`disableDrain: true`) for single-node clusters
- The `workload.openshift.io/allowed: management` annotation is required on the namespace for single-node OpenShift clusters
- Feature gate `resourceInjectorMatchCondition` limits webhook scope to pods with `k8s.v1.cni.cncf.io/networks` annotation — important when `failurePolicy` is set to `Fail`
- Feature gate `metricsExporter` enables SR-IOV Operator metrics (default: false)
- Feature gate `mellanoxFirmwareReset` (Tech Preview) resets firmware on VF changes for NVIDIA/Mellanox NICs

## Commands and Syntax

**Install via CLI (4-step process):**
```bash
# 1. Create namespace
oc create -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-sriov-network-operator
  annotations:
    workload.openshift.io/allowed: management
EOF

# 2. Create OperatorGroup
oc create -f - <<EOF
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: sriov-network-operators
  namespace: openshift-sriov-network-operator
spec:
  targetNamespaces:
  - openshift-sriov-network-operator
EOF

# 3. Create Subscription
oc create -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: sriov-network-operator-subscription
  namespace: openshift-sriov-network-operator
spec:
  channel: stable
  name: sriov-network-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

# 4. Create SriovOperatorConfig
oc create -f - <<EOF
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovOperatorConfig
metadata:
  name: default
  namespace: openshift-sriov-network-operator
spec:
  enableInjector: true
  enableOperatorWebhook: true
  logLevel: 2
  disableDrain: false
EOF
```

**Verify installation:**
```bash
oc get csv -n openshift-sriov-network-operator \
  -o custom-columns=Name:.metadata.name,Phase:.status.phase
```

**Toggle injector/webhook:**
```bash
oc patch sriovoperatorconfig default --type=merge \
  -n openshift-sriov-network-operator \
  --patch '{ "spec": { "enableInjector": <true|false> } }'

oc patch sriovoperatorconfig default --type=merge \
  -n openshift-sriov-network-operator \
  --patch '{ "spec": { "enableOperatorWebhook": <true|false> } }'
```

**Custom node selector for Config Daemon:**
```bash
oc patch sriovoperatorconfig default --type=json \
  -n openshift-sriov-network-operator \
  --patch '[{"op":"replace","path":"/spec/configDaemonNodeSelector","value":{"node-role.kubernetes.io/worker":""}}]'
```

**Single-node configuration:**
```bash
oc patch sriovoperatorconfig default --type=merge \
  -n openshift-sriov-network-operator \
  --patch '{ "spec": { "disableDrain": true, "configDaemonNodeSelector": { "node-role.kubernetes.io/master": "" } } }'
```

## Relationships

- **OLM / Operator Lifecycle Manager** — SR-IOV Operator is installed via Subscription and OperatorGroup CRs through the standard OLM pattern
- **SriovNetworkNodePolicy** — the policy CR validated by the admission controller webhook; defines how VFs are configured on nodes
- **Multus CNI / Secondary Networks** — SR-IOV network attachments are consumed via the `k8s.v1.cni.cncf.io/networks` annotation on pods
- **Node Draining** — ties into Kubernetes pod eviction and node cordoning during NIC reconfiguration
- **Hosted Control Planes** — SR-IOV Operator can be deployed on hosted clusters; pods run on worker machines, not the control plane
- **Single-Node OpenShift (SNO)** — requires special configuration (disable drain, management annotation)

## Exam-Relevant Points

- The SR-IOV Operator installs into namespace `openshift-sriov-network-operator` — this is fixed
- The `SriovOperatorConfig` CR **must** be named `default` — no other name is valid
- Installation requires bare-metal hardware with SR-IOV-capable NICs
- `cluster-admin` privileges are required to install and configure the Operator
- For **single-node OpenShift**: set `disableDrain: true` and add annotation `workload.openshift.io/allowed=management` to the namespace
- The Network Resources Injector and Operator Webhook both run as DaemonSets on **control plane nodes**
- The Subscription uses `channel: stable` and `source: redhat-operators`
- When `configDaemonNodeSelector` is updated, the Config Daemon is recreated and no new SR-IOV policies or pods can be created during that time
- The webhook `failurePolicy` defaults to `Ignore` (pod creation is not blocked if webhook is unavailable)
- The `logLevel` field defaults to `0`; set to `2` for full logging
- Verify Operator install by checking CSV phase is `Succeeded`

