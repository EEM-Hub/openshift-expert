---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/networking
source: sources/en-documentation-openshift_container_platform-421-html-virtualization-networking.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:00

## Overview

This page covers networking for OpenShift Virtualization (chapter 10), explaining how to connect virtual machines to cluster networks using the default pod network, primary user-defined networks (UDNs), and secondary network interfaces. It details masquerade binding, OVN-Kubernetes topologies (layer2, localnet), Linux bridge, SR-IOV, and supporting features like live migration networking, SSH access, MAC address pools, and service mesh integration.

## Key Concepts

- **Pods and VMs share the same network infrastructure** — containerized and virtualized workloads coexist on the same networks
- **Default pod network** is overlay-based, tunneled through the underlying machine network; provides connectivity, service abstraction, IP management, and micro-segmentation
- **Multus** is a "meta" CNI plugin enabling pods/VMs to attach to multiple network interfaces via other CNI plugins
- **Masquerade mode** is the binding mode for connecting VMs to the default pod network — uses NAT via a Linux bridge to hide VM traffic behind the pod IP
- **Ports 49152 and 49153 are reserved** by the libvirt platform; incoming traffic to these ports is dropped
- **Primary UDN (User-Defined Network)** replaces the default pod network per namespace; supports `layer2` topology for seamless live migration without NAT
- **`UserDefinedNetwork`** — namespace-scoped CRD for tenant isolation without network policies
- **`ClusterUserDefinedNetwork`** — cluster-scoped CRD for shared OVN networks across multiple namespaces
- **OVN-Kubernetes secondary network topologies**:
  - **layer2**: cluster-wide logical switch using Geneve overlay; connects VMs across nodes without extra physical infrastructure
  - **localnet**: bridges secondary network to physical underlay; supports east-west and external traffic; requires OVS configuration on nodes
- **SR-IOV**: for high-bandwidth/low-latency workloads on bare metal or RHOSP; requires SR-IOV Network Operator
- **Linux bridge**: alternative to localnet for connecting VMs to physical networks; cannot directly attach to default machine network; requires Kubernetes NMState Operator
- **Hot plugging**: secondary network interfaces can be added/removed without stopping VM (bridge binding with VirtIO, or SR-IOV)
- **KubeMacPool**: allocates unique MAC addresses from a shared pool; addresses persist across reboots
- **DPDK**: can run over SR-IOV networks for fast packet processing
- **Dedicated live migration network**: reduces impact of network saturation on tenant workloads
- **Single-stack IPv6 support** is Technology Preview only, limited to OVN-Kubernetes localnet and Linux bridge CNI
- **Public clouds** (AWS, Azure, GCP, OCI): cannot connect VMs directly to the underlay; use `layer2` topology UDNs instead
- **Jumbo frames**: supported on default pod network with OVN-Kubernetes; VM auto-gets cluster MTU via libvirt or DHCP (Windows VMs need manual `netsh` configuration)

## Commands and Syntax

**Masquerade mode VM spec:**
```yaml
apiVersion: kubevirt.io/v1
kind: VirtualMachine
metadata:
  name: example-vm
spec:
  template:
    spec:
      domain:
        devices:
          interfaces:
            - name: default
              masquerade: {}
              ports:
                - port: 80
      networks:
      - name: default
        pod: {}
```

**Dual-stack (IPv4+IPv6) with cloud-init:**
```yaml
volumes:
- cloudInitNoCloud:
    networkData: |
      version: 2
      ethernets:
        eth0:
          dhcp4: true
          addresses: [ fd10:0:2::2/120 ]
          gateway6: fd10:0:2::1
```
- Default IPv6 CIDR: `fd10:0:2::2/120`, gateway: `fd10:0:2::1` (from `Network.pod.vmIPv6NetworkCIDR`)

**Verify IPv6:**
```bash
oc get vmi <vmi-name> -o jsonpath="{.status.interfaces[*].ipAddresses}"
```

**Create VM:**
```bash
oc create -f <vm-name>.yaml
```

**SSH access methods:** `virtctl ssh`, `virtctl port-forward`, Service object, or secondary network

**UDN namespace label requirement:**
- Must add `k8s.ovn.org/primary-user-defined-network` label when creating a namespace for UDN use

## Relationships

- **OVN-Kubernetes** is the primary CNI plugin; underlies both default pod network and UDN/secondary network topologies
- **Multus** enables secondary network attachments via `NetworkAttachmentDefinition` CRDs
- **NMState Operator** (`NodeNetworkConfigurationPolicy`) configures Linux bridges, VLANs, bonding on nodes
- **SR-IOV Network Operator** manages SR-IOV devices and network attachments
- **MetalLB Operator** provides load balancing for exposing VMs as services on-premises
- **Service Mesh** integration allows monitoring/controlling traffic between pods and VMs
- **Live migration** is impacted by network choice — traffic on default pod network is interrupted during migration; layer2 UDN preserves IPs without NAT
- **cloud-init** provisions IP addresses on secondary interfaces

## Exam-Relevant Points

- **Masquerade is the default binding mode** for connecting VMs to the pod network
- **Ports 49152-49153 are reserved** by libvirt — always dropped
- Dual-stack requires **OVN-Kubernetes configured for dual-stack**; IPv6 configured via cloud-init with static address
- **layer2 topology preserves IPs during live migration** without NAT — key advantage over default pod network
- **localnet vs Linux bridge comparison**: localnet supports network policies and layer 2 access on primary NICs; Linux bridge supports trunk access but not network policies
- **SR-IOV requires bare metal or RHOSP** — not available on public clouds
- **Public clouds must use layer2 UDN topology** — cannot connect VMs directly to underlay
- UDN namespaces require the **`k8s.ovn.org/primary-user-defined-network` label**
- **Hot plug/unplug** of secondary interfaces works with bridge+VirtIO and SR-IOV bindings
- **Windows VMs require manual MTU configuration** with `netsh` (DHCP client doesn't read MTU)
- **`NetworkAttachmentDefinition`** is the CRD from Multus for attaching pods/VMs to networks
- **`NodeNetworkConfigurationPolicy`** (NNCP) is the CRD from nmstate for node network config
- **Single-stack IPv6 is Technology Preview** — not production supported

