---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/virtualization/networking
source: sources/en-documentation-openshift_container_platform-417-html-virtualization-networking.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:18

## Overview

This page covers networking for OpenShift Virtualization (OCP 4.17), including how virtual machines connect to the default pod network and secondary networks, how to expose VMs via services, and the various CNI plugins and network topologies available. It details masquerade mode, SR-IOV, Linux bridge, OVN-Kubernetes secondary networks, live migration networking, and SSH access methods.

## Key Concepts

- **VMs and pods share the same network infrastructure** — containerized and virtualized workloads coexist on the same network
- **OpenShift Virtualization cannot run on single-stack IPv6 clusters**
- **Default pod network** is overlay-based, tunneled through the underlying machine network; provides connectivity, service abstraction, IP management, and micro-segmentation
- **Multus** is a "meta" CNI plugin that enables pods/VMs to connect to multiple network interfaces using other CNI plugins
- **Network Attachment Definition (NAD)** — CRD from Multus that attaches pods/VMs to one or more networks
- **Node Network Configuration Policy (NNCP)** — CRD from nmstate that describes requested network configuration on nodes
- **Masquerade mode** is the binding mode for connecting VMs to the default pod network; uses NAT via a Linux bridge
- **Secondary networks** can use: OVN-Kubernetes (layer2 or localnet), SR-IOV, or Linux bridge CNI
- **OVN-Kubernetes localnet** is the **recommended** way to expose VMs to the underlying physical network
- **OVN-Kubernetes layer2** creates a cluster-wide logical switch using Geneve overlay — no extra physical networking needed
- **Hot plugging** of secondary network interfaces is supported for bridge binding (VirtIO driver) and SR-IOV binding
- **KubeMacPool** allocates unique MAC addresses from a shared pool; addresses persist across reboots
- **Ports 49152 and 49153 are reserved** by the libvirt platform — incoming traffic to these ports is dropped
- **Traffic on the default pod network is interrupted during live migration**
- **Connecting VMs directly to underlay is not supported on ROSA** (Red Hat OpenShift Service on AWS)

## Commands and Syntax

**Masquerade mode (default pod network):**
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

**Dual-stack (IPv4/IPv6) with cloud-init:**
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

**Verify IPv6:**
```bash
oc get vmi <vmi-name> -o jsonpath="{.status.interfaces[*].ipAddresses}"
```

**Exposing VM as a service (NodePort example):**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: example-service
spec:
  selector:
    special: key    # must match VM template labels
  type: NodePort
  ports:
    protocol: TCP
    port: 80
    targetPort: 9376
    nodePort: 30000
```

**SSH access methods:**
- `virtctl ssh` — create key pair, add public key to VM, connect with private key
- `virtctl port-forward` — add to `.ssh/config`, connect via OpenSSH
- Service-based — create a Service, connect to exposed IP/port
- Secondary network — attach VM to secondary network, connect to allocated IP

## Relationships

- **Multus CNI** → enables multiple network attachments; foundational for secondary networks
- **OVN-Kubernetes** → primary CNI for pod network; also provides secondary network topologies (layer2, localnet)
- **nmstate / Kubernetes NMState Operator** → manages node network config (NNCP) for Linux bridges, VLANs, bonding
- **SR-IOV Network Operator** → required for SR-IOV device and network management
- **MetalLB Operator** → enables LoadBalancer services on bare-metal/on-prem clusters
- **OpenShift Service Mesh** → VMs can be connected for traffic monitoring and control
- **cloud-init** → used for IP address provisioning on secondary networks and dual-stack config
- **QEMU guest agent** → collects network information for IP address viewing
- **Live migration** → can use a dedicated Multus network to avoid tenant workload impact

## Exam-Relevant Points

- **Masquerade is the required binding mode** for connecting VMs to the default pod network (not bridge)
- **VMs must use DHCP** to acquire IPv4 addresses when using masquerade mode
- **OVN-Kubernetes localnet is recommended** over Linux bridge for exposing VMs to physical networks
- **localnet requires OVS bridge config via NNCP** before creating the NAD; layer2 does not
- **Linux bridge CNI supports trunk access; OVN-Kubernetes localnet does not**
- **OVN-Kubernetes localnet supports network policies; Linux bridge does not**
- **Dual-stack requires OVN-Kubernetes CNI** configured for dual-stack
- **Service types**: ClusterIP (default, internal), NodePort (external via node ports), LoadBalancer (external via cloud LB)
- **ipFamilyPolicy values**: SingleStack, PreferDualStack, RequireDualStack
- **SR-IOV setup order**: SriovNetworkNodePolicy → SriovNetwork → VM config
- **Linux bridge setup order**: NNCP → NAD → VM config
- **OVN-Kubernetes secondary setup**: NAD (+ NNCP for localnet) → VM config
- **Labels on VM template propagate to pods** — must match Service selector
- **Windows VMs without VirtIO driver** need manual MTU configuration via `netsh`
- **Cannot run OpenShift Virtualization on single-stack IPv6**
- **Cannot connect VMs directly to underlay on ROSA**

