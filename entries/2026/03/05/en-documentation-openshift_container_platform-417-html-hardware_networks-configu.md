---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks/configuring-hardware-offloading
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks-configu.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:21

## Overview
Hardware offloading in OpenShift Container Platform allows cluster administrators to offload network processing tasks from the host CPU to SmartNICs (dedicated processors on network interface controllers). This is configured through the SR-IOV Network Operator and requires bare metal nodes with compatible SmartNICs, using the OVN-Kubernetes network plugin. The configuration involves multiple steps: setting the SR-IOV Operator to systemd mode, creating a dedicated MachineConfigPool, defining SR-IOV network node policies with switchdev mode, creating network attachment definitions, and annotating pods.

## Key Concepts
- **Hardware offloading** diverts network processing from CPU to a dedicated processor on the NIC (SmartNIC), improving data transfer speeds and reducing CPU load
- **SmartNIC** — a network interface controller capable of handling computationally-heavy network tasks (analogous to a GPU for graphics)
- Only **two communication types** are supported: pod-to-pod and pod-to-ClusterIP-service (backed by regular pods)
- Hardware offloading is **not compatible with DPDK applications**
- Offloading only occurs when both endpoints are on nodes with compatible SmartNICs; mixed scenarios are limited by the regular node's performance
- Enabling offloading on a node **without configuring pods to use it** can result in **decreased throughput**
- Cannot configure hardware offloading for pods managed by OpenShift itself
- Requires **OVN-Kubernetes** network plugin with `gatewayConfig.routingViaHost` set to `false`

## Commands and Syntax

**1. Set SR-IOV Operator to systemd mode** — `SriovOperatorConfig` CR:
```yaml
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovOperatorConfig
metadata:
  name: default  # must be "default"
  namespace: openshift-sriov-network-operator
spec:
  enableInjector: true
  enableOperatorWebhook: true
  configurationMode: "systemd"  # required for hardware offloading
  logLevel: 2
```

**2. Create dedicated MachineConfigPool:**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: mcp-offloading
spec:
  machineConfigSelector:
    matchExpressions:
      - {key: machineconfiguration.openshift.io/role, operator: In, values: [worker,mcp-offloading]}
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/mcp-offloading: ""
```
```bash
oc label node worker-2 node-role.kubernetes.io/mcp-offloading=""
```

**3. Create SriovNetworkPoolConfig** to link MCP to offloading:
```yaml
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetworkPoolConfig
metadata:
  name: sriovnetworkpoolconfig-offload
  namespace: openshift-sriov-network-operator
spec:
  ovsHardwareOffloadConfig:
    name: mcp-offloading
```

**4. SR-IOV Network Node Policy** with switchdev:
```yaml
apiVersion: sriovnetwork.openshift.io/v1
kind: SriovNetworkNodePolicy
metadata:
  name: sriov-node-policy
  namespace: openshift-sriov-network-operator
spec:
  deviceType: netdevice    # required, vfio-pci NOT supported
  eSwitchMode: "switchdev"  # required for offloading
  nicSelector:
    deviceID: "1019"
    rootDevices: ["0000:d8:00.0"]
    vendor: "15b3"
    pfNames: ["ens8f0"]
  nodeSelector:
    feature.node.kubernetes.io/network-sriov.capable: "true"
  numVfs: 6
  resourceName: mlxnics
```

**5. VF for OVN-Kubernetes management port** (performance optimization):
- Use `pfNames: ["ens8f0#0-0"]` to reserve VF 0 for management
- Use `pfNames: ["ens8f0#1-5"]` for remaining VFs
- Label nodes: `oc label node <node> network.operator.openshift.io/smart-nic=`
- Create ConfigMap `hardware-offload-config` in `openshift-network-operator` namespace with `mgmt-port-resource-name: openshift.io/mgmtvf`

**6. NetworkAttachmentDefinition:**
```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: net-attach-def
  namespace: net-attach-def
  annotations:
    k8s.v1.cni.cncf.io/resourceName: openshift.io/mlxnics
spec:
  config: '{"cniVersion":"0.3.1","name":"ovn-kubernetes","type":"ovn-k8s-cni-overlay","ipam":{},"dns":{}}'
```

**7. Pod annotation to use offloading:**
```yaml
metadata:
  annotations:
    v1.multus-cni.io/default-network: net-attach-def/net-attach-def
```

## Relationships
- **SR-IOV Network Operator** — must be installed first; manages the entire offloading lifecycle
- **OVN-Kubernetes** — required network plugin; hardware offloading works with OVS (Open vSwitch) which OVN-Kubernetes uses
- **MachineConfigPool** — used to group and manage bare metal nodes with SmartNICs; applying `SriovNetworkPoolConfig` causes node drain and restart
- **Multus CNI** — the NetworkAttachmentDefinition and pod annotations use Multus for attaching the offloaded network
- **DPDK** — explicitly incompatible with hardware offloading (mutually exclusive features)
- **OpenStack (RHOSP)** — has a specific variant using `deviceType: switchdev`, `isRdma: true`, and `netFilter` selector

## Exam-Relevant Points
- Hardware offloading requires **bare metal nodes** with SmartNICs — not available on VMs
- The SR-IOV Operator must be set to **`configurationMode: "systemd"`** specifically for hardware offloading
- The `SriovOperatorConfig` resource **must be named `default`**
- `eSwitchMode` must be set to **`"switchdev"`** in the SriovNetworkNodePolicy
- `deviceType` must be **`netdevice`** — `vfio-pci` is **not supported** for hardware offloading
- Only **pod-to-pod** and **pod-to-ClusterIP-service** traffic types are supported
- **Not compatible with DPDK**
- Requires OVN-Kubernetes with `gatewayConfig.routingViaHost: false`
- Applying `SriovNetworkPoolConfig` **drains and restarts nodes** in the MCP
- Enabling offloading without configuring pods to use it **decreases throughput**
- The `pfNames` field supports VF range syntax (e.g., `ens8f0#0-0`, `ens8f0#1-5`) to partition VFs between management and workload use

