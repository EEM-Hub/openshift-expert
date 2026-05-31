---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks/using-dpdk-and-rdma
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks-using-d.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:22

## Overview
This page covers how to run containerized Data Plane Development Kit (DPDK) and Remote Direct Memory Access (RDMA) applications on OpenShift Container Platform 4.17 using SR-IOV (Single Root I/O Virtualization) network hardware. It provides detailed procedures for configuring SR-IOV virtual functions with Intel and Mellanox NICs, running rootless DPDK workloads with the TAP CNI plugin, and creating a DPDK base container image.

## Key Concepts
- **DPDK (Data Plane Development Kit)**: A set of libraries for fast packet processing that bypasses the kernel network stack, requiring hugepages and dedicated CPUs
- **RDMA (Remote Direct Memory Access)**: Allows direct memory access between computers without involving the CPU, used for high-performance networking
- **SR-IOV Virtual Functions (VFs)**: Hardware-virtualized network interfaces that can be assigned directly to pods for near-native performance
- **Hugepages**: Large memory pages (2Mi or 1Gi) required by DPDK applications; mounted as `emptyDir` volumes with medium `HugePages`
- **`vfio-pci` device type**: Used for Intel NICs in DPDK mode
- **`netdevice` device type**: Used for Mellanox NICs in DPDK mode (VF appears as kernel network interface inside container)
- **`isRdma: true`**: Required for Mellanox cards to work in DPDK mode; not needed for Intel
- **`needVhostNet: true`**: Mounts `/dev/net/tun` and `/dev/vhost-net` into the container, enabling TAP device creation for rootless DPDK workloads
- **TAP CNI plugin**: Enables rootless DPDK workloads by providing a `virtio-user` exception path to inject packets (like log messages) into the kernel
- **SR-IOV network resource injector**: An admission controller that automatically adds SR-IOV device resource requests/limits to pods (enabled by default, disable via `enableInjector: false` in `SriovOperatorConfig`)
- **Required security capabilities for DPDK pods**: `IPC_LOCK`, `SYS_RESOURCE`, `NET_RAW`
- **Guaranteed QoS**: DPDK pods need exclusive CPUs allocated via kubelet's `static` CPU Manager policy, achieved by setting equal resource requests and limits

## Commands and Syntax

**Intel NIC DPDK setup (3-step process):**
1. Create `SriovNetworkNodePolicy` with `deviceType: vfio-pci`, vendor `"8086"`
2. Create `SriovNetwork` referencing the resource
3. Create Pod with hugepage volume and SR-IOV network annotation

```bash
oc create -f intel-dpdk-node-policy.yaml
oc create -f intel-dpdk-network.yaml
oc create -f intel-dpdk-pod.yaml
```

**Mellanox NIC DPDK setup (3-step process):**
1. Create `SriovNetworkNodePolicy` with `deviceType: netdevice`, `isRdma: true`, vendor `"15b3"`
2. Create `SriovNetwork` referencing the resource
3. Create Pod with hugepage volume and SR-IOV network annotation

```bash
oc create -f mlx-dpdk-node-policy.yaml
oc create -f mlx-dpdk-network.yaml
oc create -f mlx-dpdk-pod.yaml
```

**Rootless DPDK with TAP CNI (requires OCP 4.14+):**
- Set `needVhostNet: true` in `SriovNetworkNodePolicy`
- Set SELinux boolean: `setsebools container_use_devices=on` on all nodes (via MCO)
- Create `NetworkAttachmentDefinition` for TAP with `selinuxcontext: "system_u:system_r:container_t:s0"`
- Pod uses `runtimeClassName: performance-cnf-performanceprofile`

**Hugepage configuration in pod spec:**
```yaml
resources:
  limits:
    hugepages-1Gi: "4Gi"   # or hugepages-2Mi
  requests:
    hugepages-1Gi: "4Gi"
volumes:
- name: hugepage
  emptyDir:
    medium: HugePages
```

**1Gi hugepages require kernel arguments:** `default_hugepagesz=1GB`, `hugepagesz=1G`, `hugepages=16`

## Relationships
- **SR-IOV Network Operator**: Must be installed before any DPDK/RDMA configuration; manages `SriovNetworkNodePolicy` and `SriovNetwork` CRs
- **CPU Manager**: DPDK pods require `static` CPU Manager policy for exclusive CPU allocation
- **Machine Config Operator (MCO)**: Used to set SELinux booleans and kernel arguments on nodes
- **Performance Profile / Node Tuning Operator**: Referenced via `runtimeClassName` for rootless DPDK; used to configure hugepages and CPU isolation
- **Multus CNI**: The `k8s.v1.cni.cncf.io/networks` annotation is a Multus feature for attaching additional networks
- **`app-netutil` library**: Optional library providing API methods for gathering network information about a container's parent pod

## Exam-Relevant Points
- **Intel vs Mellanox difference**: Intel uses `deviceType: vfio-pci`; Mellanox uses `deviceType: netdevice` with `isRdma: true`
- **Intel vendor code**: `8086`; **Mellanox vendor code**: `15b3`
- **Three required capabilities** for DPDK/RDMA pods: `IPC_LOCK`, `SYS_RESOURCE`, `NET_RAW`
- **Hugepage sizes**: `hugepages-1Gi` and `hugepages-2Mi` must be configured separately; 1Gi requires kernel arguments
- **SR-IOV resource injector** automatically adds device resource requests if not specified; can be disabled in `SriovOperatorConfig`
- **Applying `SriovNetworkNodePolicy` may drain and reboot nodes** — ensure enough available nodes for evicted workloads
- **All SR-IOV operator resources live in namespace**: `openshift-sriov-network-operator`
- **Rootless DPDK** (OCP 4.14+): requires `needVhostNet: true`, TAP CNI, SELinux boolean `container_use_devices=on`, and a performance profile runtime class
- **`SriovNetwork` must specify `networkNamespace`** matching the target namespace where pods will run
- **Node selector** `feature.node.kubernetes.io/network-sriov.capable: "true"` identifies SR-IOV capable nodes

