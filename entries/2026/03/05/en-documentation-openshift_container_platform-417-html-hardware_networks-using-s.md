---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks/using-sriov-multicast
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks-using-s.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:22

## Overview
This page covers how to configure and use high performance multicast on SR-IOV hardware networks in OpenShift Container Platform. It explains why SR-IOV is preferred over OVN-Kubernetes default multicast for high-bandwidth applications and walks through the three-step configuration process.

## Key Concepts
- OVN-Kubernetes supports multicast on the default network, but only for **low-bandwidth** use cases (coordination, service discovery)
- For **high-bandwidth multicast** (IPTV, videoconferencing), use **SR-IOV** hardware for near-native performance
- Multicast packets must be sent/received through the **additional SR-IOV interface**, not the default pod network
- The **physical network** controls multicast routing and topology — OpenShift does not manage this
- The SR-IOV Network Operator must be installed before configuring multicast

## Commands and Syntax
Three resources are created in sequence:

1. **SriovNetworkNodePolicy** — defines VFs on the physical NIC:
   - `namespace: openshift-sriov-network-operator`
   - `numVfs: 4` — number of virtual functions
   - `nicSelector` — targets specific hardware (vendor, pfNames, rootDevices)
   - `nodeSelector` with `feature.node.kubernetes.io/network-sriov.capable: "true"`

2. **SriovNetwork** — creates the network attachment with IPAM:
   - Uses `host-local` IPAM with multicast routes: `224.0.0.0/5` and `232.0.0.0/5`
   - These routes override the static multicast route set by the default network provider
   - If using DHCP for IPAM, the DHCP server must provision those same default routes

3. **Pod** with SR-IOV annotation:
   - Annotation: `k8s.v1.cni.cncf.io/networks: nic1`
   - `NET_ADMIN` capability required **only** if the app needs to assign a multicast IP to the SR-IOV interface

## Relationships
- **SR-IOV Network Operator** — must be installed first; provides the CRDs used here
- **OVN-Kubernetes** — provides default multicast (low-bandwidth only); SR-IOV multicast supplements it
- **Multus / CNI** — the `k8s.v1.cni.cncf.io/networks` annotation attaches the additional SR-IOV interface
- **IPAM (host-local or DHCP)** — must include multicast route overrides
- **Physical network infrastructure** — controls actual multicast routing/topology outside OpenShift

## Exam-Relevant Points
- SR-IOV multicast is for **high-bandwidth** apps; OVN-Kubernetes multicast is for **low-bandwidth** only
- Multicast routes `224.0.0.0/5` and `232.0.0.0/5` must be configured in IPAM to override default network provider routes
- The physical network (not OpenShift) controls multicast routing and topology for SR-IOV interfaces
- `NET_ADMIN` capability is needed only when the pod assigns a multicast IP to the SR-IOV interface
- All SR-IOV resources are created in `openshift-sriov-network-operator` namespace
- Node selector uses `feature.node.kubernetes.io/network-sriov.capable: "true"` to target capable nodes

