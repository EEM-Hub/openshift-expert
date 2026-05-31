---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks/use-cases-secondary-network
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks-use-cas.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:23

## Overview
This page covers the use cases and available CNI plugins for configuring secondary (additional) networks in OpenShift Container Platform. Secondary networks enable network isolation for performance (traffic management) and security (tenant separation, sensitive data isolation), while all pods retain connectivity to the cluster-wide default network via `eth0`.

## Key Concepts
- **Secondary networks** provide network isolation separate from the cluster-wide default pod network
- Two primary reasons for secondary networks: **performance** (traffic management across planes) and **security** (isolating sensitive/private data between tenants)
- All pods always retain their `eth0` interface on the cluster-wide default network regardless of secondary networks
- Secondary network interfaces are named `net1`, `net2`, etc. (managed by **Multus CNI**)
- To attach secondary interfaces to a pod, you create either a **`UserDefinedNetwork` CR** or a **`NetworkAttachmentDefinition` CR**
- Each CR contains a CNI configuration that defines how the interface is created

## Commands and Syntax
```bash
# View network interfaces for a pod
oc exec -it <pod_name> -- ip a
```

## CNI Plugins Available for Secondary Networks
| Plugin | Purpose |
|--------|---------|
| **bridge** | Pods on same host communicate with each other and the host |
| **bond-cni** | Aggregate multiple interfaces into a single bonded interface |
| **host-device** | Pod access to a physical Ethernet device on the host |
| **ipvlan** | Cross-host pod communication; pods share parent MAC address |
| **VLAN** | VLAN-based network isolation and connectivity |
| **macvlan** | Cross-host pod communication; each pod gets a unique MAC address |
| **TAP** | Creates TAP device in container namespace for user-space packet handling |
| **SR-IOV** | Pods attach to virtual function (VF) on SR-IOV capable hardware |
| **route-override** | Pods can override and set routes |

## Relationships
- **Multus CNI**: The meta-plugin that enables attaching multiple network interfaces to pods
- **OVN-Kubernetes**: The default cluster network plugin; secondary networks operate alongside it
- **SR-IOV**: Ties into hardware network configuration (separate hardware networks documentation)
- **NetworkAttachmentDefinition / UserDefinedNetwork CRs**: The API objects used to define secondary network attachments
- **Multicast**: Can be enabled per-project as a related networking feature

## Exam-Relevant Points
- Default pod interface is always `eth0`; secondary interfaces are `net1`, `net2`, etc.
- **ipvlan vs macvlan**: ipvlan shares the parent MAC address; macvlan gives each pod a unique MAC address
- Two CR types can define secondary networks: `UserDefinedNetwork` and `NetworkAttachmentDefinition`
- Secondary networks do **not** replace the default cluster network — all pods keep cluster-wide connectivity
- Know the distinction between bridge (same-host only) vs macvlan/ipvlan (cross-host communication)
- SR-IOV requires SR-IOV capable hardware and uses virtual functions (VFs)

