---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks/secondary-networks
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks-seconda.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:23

## Overview

This page covers how to create and configure secondary (additional) networks in OpenShift Container Platform 4.17. It details OVN-Kubernetes secondary networks using `NetworkAttachmentDefinition` (NAD) resources with layer 2, layer 3, and localnet topologies, as well as secondary networks using other CNI plugins including bridge, bond, host-device, IPAM (DHCP, static, whereabouts), and VLAN configurations.

## Key Concepts

- **NetworkAttachmentDefinition (NAD)**: The CRD used to define secondary network interfaces for pods. Network names must be unique across the cluster.
- **OVN-Kubernetes secondary network topologies**: Three types — **layer2** (cluster-wide logical switch, L2 only), **localnet** (connects workloads to a physical network via OVS bridge), and layer3 (routed).
- **CNI plugin type for OVN-K**: Must be set to `ovn-k8s-cni-overlay` with `cniVersion: 0.3.1`.
- **Bridge mappings**: Required for localnet topology — maps a secondary network name to an OVS bridge using `NodeNetworkConfigurationPolicy` (NNCP) from the NMState Operator.
- **Network names are not namespaced**: A network named `l2-network` can be referenced by NADs in different namespaces, enabling cross-namespace pod communication on the same secondary network.
- **MultiNetworkPolicy**: Controls traffic on secondary networks. When `subnets` is defined, `podSelector`, `namespaceSelector`, and `ipBlock` selectors are available. Without `subnets`, only `ipBlock` is allowed.
- **Pod annotation**: `k8s.v1.cni.cncf.io/networks` attaches pods to secondary networks.
- **Static IP on pods**: Only possible on layer2/localnet topologies when the NAD does **not** define `subnets`.
- **Bridge CNI plugin**: Creates a virtual bridge on the host; supports VLAN tagging, hairpin mode, promiscuous mode, MAC spoof checking.
- **Bond CNI plugin**: Aggregates multiple interfaces (SR-IOV VFs only) into a single logical bonded interface for redundancy.
- **Host-device CNI plugin**: Moves a host device into the pod's network namespace; specify device by `device`, `hwaddr`, `kernelpath`, or `pciBusID` (only one).
- **IPAM options**: `dhcp`, `static`, and `whereabouts` (cluster-wide IPAM with range-based allocation and overlap detection).
- **Supported platforms for OVN-K secondary networks**: Bare metal, IBM Power, IBM Z, IBM LinuxONE, VMware vSphere, RHOSP.

## Commands and Syntax

**OVN-Kubernetes localnet NAD config (JSON)**:
```json
{
  "cniVersion": "0.3.1",
  "name": "localnet1",
  "type": "ovn-k8s-cni-overlay",
  "topology": "localnet",
  "subnets": "202.10.130.112/28",
  "vlanID": 33,
  "mtu": 1500,
  "netAttachDefName": "ns1/localnet-network",
  "excludeSubnets": "10.100.200.0/29"
}
```

**OVN-Kubernetes layer2 NAD config (JSON)**:
```json
{
  "cniVersion": "0.3.1",
  "name": "l2-network",
  "type": "ovn-k8s-cni-overlay",
  "topology": "layer2",
  "subnets": "10.100.200.0/24",
  "mtu": 1300,
  "netAttachDefName": "ns1/l2-network",
  "excludeSubnets": "10.100.200.0/29"
}
```

**Bridge mapping via NNCP (sharing br-ex)**:
```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: mapping
spec:
  nodeSelector:
    node-role.kubernetes.io/worker: ''
  desiredState:
    ovn:
      bridge-mappings:
      - localnet: localnet1
        bridge: br-ex
        state: present
```

**Bridge mapping via NNCP (dedicated bridge with separate NIC)**:
```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: ovs-br1-multiple-networks
spec:
  nodeSelector:
    node-role.kubernetes.io/worker: ''
  desiredState:
    interfaces:
    - name: ovs-br1
      type: ovs-bridge
      state: up
      bridge:
        allow-extra-patch-ports: true
        port:
        - name: eth1
    ovn:
      bridge-mappings:
      - localnet: localnet2
        bridge: ovs-br1
        state: present
```

**Attaching a pod to a secondary network**:
```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: l2-network
```

**Pod with static IP on secondary network** (only when NAD has no `subnets`):
```yaml
metadata:
  annotations:
    k8s.v1.cni.cncf.io/networks: '[
      {
        "name": "l2-network",
        "mac": "02:03:04:05:06:07",
        "interface": "myiface1",
        "ips": ["192.0.2.20/24"]
      }
    ]'
```

**MultiNetworkPolicy with ipBlock**:
```yaml
apiVersion: k8s.cni.cncf.io/v1beta1
kind: MultiNetworkPolicy
metadata:
  name: ingress-ipblock
  annotations:
    k8s.v1.cni.cncf.io/policy-for: default/flatl2net
spec:
  podSelector:
    matchLabels:
      name: access-control
  policyTypes:
  - Ingress
  ingress:
  - from:
    - ipBlock:
        cidr: 10.200.0.0/30
```

**VLAN uplink command**:
```shell
bridge vlan add vid VLAN_ID dev DEV
```

## Relationships

- **NMState Operator**: Required to create `NodeNetworkConfigurationPolicy` resources for localnet bridge mappings.
- **Multus CNI**: Underpins the ability to attach multiple networks to pods via NADs; bridge, bond, host-device, and VLAN plugins are Multus-managed.
- **OVN-Kubernetes**: The primary network plugin that also supports secondary networks in layer2/localnet topologies.
- **SR-IOV**: Bond CNI only supports SR-IOV Virtual Functions for bonding; host-device plugin can also consume SR-IOV devices.
- **Cluster Network Operator (CNO)**: Manages default MTU calculation for secondary networks when not explicitly set.
- **MultiNetworkPolicy**: Extends Kubernetes NetworkPolicy concepts to secondary networks via `k8s.cni.cncf.io/v1beta1` API group.
- **Whereabouts IPAM**: Cluster-wide IP address management plugin that detects overlapping ranges and works across nodes.

## Exam-Relevant Points

- **NAD network names must be unique** across the cluster — multiple NADs with different configs referencing the same network name is unsupported.
- **OVN-K secondary network topologies**: `layer2` and `localnet` (and layer3). Layer2 only allows intra-cluster pod communication.
- **CNI type for OVN-K secondaries is `ovn-k8s-cni-overlay`** with `cniVersion: 0.3.1`.
- **localnet requires bridge mappings** configured via NNCP; the localnet name in the NNCP must match the `name` field in the NAD.
- **Single NIC nodes must use `br-ex`**; multi-NIC nodes can use a dedicated bridge for traffic isolation.
- **Cannot modify `br-ex` or its interfaces via NNCP post-install** — must use a secondary interface as a workaround.
- **Static IP for pods** is only available on layer2/localnet and only when `subnets` is **not** defined in the NAD.
- **MultiNetworkPolicy selectors depend on `subnets`**: with subnets → podSelector/namespaceSelector/ipBlock; without subnets → ipBlock only.
- **Pod annotation** `k8s.v1.cni.cncf.io/networks` is how you attach secondary networks to pods.
- **Bond CNI only supports SR-IOV VFs** for bonding.
- **Host-device plugin**: specify device by exactly one of `device`, `hwaddr`, `kernelpath`, or `pciBusID`.
- **Whereabouts IPAM** provides cluster-wide IP management with overlap detection; `host-local` is node-scoped only.
- **Bridge CNI VLAN parameter** enables `vlan_filtering` on the bridge and tags traffic on the host-side veth.

