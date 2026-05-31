---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks/about-sriov
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks-about-s.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:20

## Overview
Single Root I/O Virtualization (SR-IOV) is a PCI device specification that allows a single physical network device to be shared across multiple pods in OpenShift Container Platform. The SR-IOV Network Operator manages the full SR-IOV stack, splitting a physical function (PF) into multiple virtual functions (VFs) to provide high-bandwidth, low-latency networking for applications on bare metal or RHOSP infrastructure.

## Key Concepts
- **Physical Function (PF):** The host-visible SR-IOV-compliant network device
- **Virtual Function (VF):** A lightweight function split from the PF, usable like a regular network device
- **Two driver modes:**
  - `netdevice` — exposes VF as a regular kernel network device in the container's netns
  - `vfio-pci` — exposes VF as a character device mounted in the container
- **Supported platforms:** Bare metal and Red Hat OpenStack Platform (RHOSP) only
- **Multi-network policies** on SR-IOV networks are **Technology Preview** — kernel NICs only, not supported for DPDK applications, and may reduce performance
- The SR-IOV Network resources injector adds the `resource` field to **only the first container** in a pod

## Commands and Syntax
Enable SR-IOV on a node:
```bash
oc label node <node_name> feature.node.kubernetes.io/network-sriov.capable="true"
```

## SR-IOV Operator Components
| Component | Role |
|-----------|------|
| **SR-IOV network config daemon** | DaemonSet on worker nodes; discovers and initializes SR-IOV devices |
| **SR-IOV Network Operator webhook** | Admission controller; validates CRs, sets defaults |
| **SR-IOV Network resources injector** | Admission controller; patches pod specs with VF resource requests/limits |
| **SR-IOV network device plugin** | Discovers, advertises, and allocates VF resources to the scheduler |
| **SR-IOV CNI plugin** | Attaches VF interfaces directly into pods |
| **SR-IOV InfiniBand CNI plugin** | Attaches InfiniBand VF interfaces into pods |

Key CRs managed by the Operator:
- `NetworkAttachmentDefinition` — generated for the SR-IOV CNI
- `SriovNetworkNodeState` — per-node CR with `spec.interfaces` field
- `SriovOperatorConfig` (named `default`) — controls webhook and injector enablement

## Relationships
- **SR-IOV Network Operator** — installed and configured via the Networking Operators documentation
- **Additional/secondary networks** — SR-IOV VFs are attached as additional networks to pods
- **OpenShift Virtualization** — VMs can connect to SR-IOV networks
- **Multi-network policy** — can be configured on SR-IOV networks (Tech Preview, kernel NICs only)
- **Node Feature Discovery** — the `feature.node.kubernetes.io/network-sriov.capable` label marks SR-IOV-capable nodes
- **Device plugin framework** — SR-IOV uses the Kubernetes device plugin mechanism for resource scheduling

## Exam-Relevant Points
- SR-IOV is supported **only on bare metal and RHOSP** — not on cloud platforms like AWS/Azure/GCP
- Two driver types: `netdevice` (kernel network device) vs `vfio-pci` (character device)
- The resources injector patches **only the first container** in a pod
- The webhook and injector are **enabled by default** and can be disabled via the `default` `SriovOperatorConfig` CR
- Multi-network policy on SR-IOV is **Technology Preview** and **not supported for DPDK**
- The node label to enable SR-IOV is `feature.node.kubernetes.io/network-sriov.capable="true"`
- The SR-IOV config daemon runs as a **DaemonSet on worker nodes**
- Certified hardware can be verified at the Red Hat Ecosystem Catalog

