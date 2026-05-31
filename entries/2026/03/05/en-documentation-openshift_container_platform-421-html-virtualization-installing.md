---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/virtualization/installing
source: sources/en-documentation-openshift_container_platform-421-html-virtualization-installing.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:00

## Overview

This page covers the prerequisites, platform compatibility, hardware requirements, and cluster preparation steps needed before installing OpenShift Virtualization on OpenShift Container Platform 4.21. It details supported platforms (bare metal, cloud, ARM64, IBM Z), resource overhead calculations, live migration requirements, storage considerations, and high-availability options.

## Key Concepts

- **Compatible platforms**: On-premise bare metal, ARM64 bare metal, IBM Z/LinuxONE (LPARs), and select cloud platforms (AWS, ROSA, OCI, ARO are GA; Google Cloud is Tech Preview)
- **RHCOS required**: Worker nodes must run Red Hat Enterprise Linux CoreOS — RHEL worker nodes are **not supported**
- **Default storage class**: You must create a default storage class; if both OCP and OpenShift Virtualization defaults exist, the virtualization class takes precedence
- **Storage annotation**: Mark a storage class as virtualization default with `storageclass.kubevirt.io/is-default-virt-class: "true"`
- **RWX + Block preferred**: `ReadWriteMany` access mode is required for live migration; `Block` volume mode outperforms `Filesystem`
- **RWO blocks live migration**: VMs with `ReadWriteOnce` storage or passthrough devices (GPUs) cannot live migrate — set `evictionStrategy: None`
- **Single-node OpenShift (SNO)**: No HA, no pod disruption budgets, no live migration, no eviction strategies
- **ARM64 limitations**: Linux guests only, no live migration, no hotplug; RHEL 10 supports instance types/preferences but not templates
- **IBM Z limitations**: No memory hotplug, no SR-IOV, no PCI passthrough, no vTPM, no UEFI, no Windows VMs, no HugePages, no FIPS mode; default CPU model is `gen15b`
- **AWS bare metal**: No SR-IOV or bridge CNI; use OVN-Kubernetes secondary overlay networks instead; EBS gp2 does not support live migration
- **Live migration network**: A dedicated Multus network is highly recommended to avoid network saturation
- **Default parallel migrations**: 5 concurrent migrations per cluster

## Commands and Syntax

**Memory overhead per VM calculation:**
```
Memory overhead ≈ (0.002 × requested memory)
  + 218 MiB
  + 8 MiB × (number of vCPUs)
  + 16 MiB × (number of graphics devices)
  + (additional overhead: 1 GiB per SR-IOV/GPU, 256 MiB for SEV, 53 MiB for TPM)
```

**Cluster overhead estimates:**
```
Infrastructure node memory overhead ≈ 150 MiB (+ 2179 MiB total across all infra nodes)
Worker node memory overhead ≈ 360 MiB
Infrastructure CPU overhead ≈ 4 cores total
Worker CPU overhead ≈ 2 cores + VM CPU overhead
Storage overhead ≈ 10 GiB per node
```

**Live migration spare memory calculation:**
```
(Max nodes draining in parallel) × (Highest total VM memory request across nodes)
```

**Storage class annotation for virtualization default:**
```yaml
metadata:
  annotations:
    storageclass.kubevirt.io/is-default-virt-class: "true"
```

**AWS bare metal instance type example:** `c5n.metal` (x86_64) specified in `install-config.yaml`

## Relationships

- **Storage**: Ties to CSI drivers, VolumeSnapshotClass, Red Hat OpenShift Data Foundation (ODF), and storage profiles
- **Networking**: Connects to OVN-Kubernetes secondary overlay networks, Multus for dedicated migration networks, SR-IOV (platform-dependent)
- **Live migration**: Depends on RWX storage, sufficient RAM/bandwidth, compatible CPU models across nodes, and node affinity rules
- **High availability**: Links to MachineHealthCheck (IPI), Node Health Check Operator, Self Node Remediation, and Fence Agents Remediation
- **VM access**: Uses `virtctl` CLI, web console, NodePort or LoadBalancer services
- **ODF**: Requires dedicated storage class for Windows VM disks; Ceph RBD preferred over CephFS

## Exam-Relevant Points

- **RWX access mode + Block volume mode** is the recommended storage configuration for OpenShift Virtualization
- Worker nodes **must** use RHCOS (not RHEL)
- VMs with RWO storage **cannot** live migrate — must set `evictionStrategy: None`
- The annotation `storageclass.kubevirt.io/is-default-virt-class: "true"` designates the default virtualization storage class
- Memory overhead formula: **218 MiB base + 0.2% of requested memory + 8 MiB per vCPU + 16 MiB per graphics device**
- Infrastructure nodes need **4 additional CPU cores** total; each worker node needs **2 additional cores** for virtualization management
- **10 GiB** storage overhead per node for OpenShift Virtualization installation
- SNO does **not** support live migration, HA, or eviction strategies
- ARM64: Linux guests only, no live migration
- IBM Z default CPU model: `gen15b`
- AWS bare metal: no SR-IOV, no bridge CNI — use OVN-Kubernetes secondary overlay
- Google Cloud support for OpenShift Virtualization is **Technology Preview** only
- Live migration requires shared storage (RWX), sufficient RAM/bandwidth, and compatible host CPU models
- A **dedicated Multus network** for live migration is highly recommended
- Default max parallel migrations: **5**

