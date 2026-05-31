---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/sno-configure-for-vdu
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-sno-config.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:03

## Overview
This page provides the reference configuration for single-node OpenShift (SNO) clusters running virtual distributed unit (vDU) application workloads at the network edge. It covers hardware requirements, firmware settings for low latency, workload partitioning, network prerequisites, disk encryption with TPM, and the recommended MachineConfig CRs applied during cluster installation via the GitOps Zero Touch Provisioning (ZTP) pipeline.

## Key Concepts

- **vDU (virtual Distributed Unit)**: A telecom workload running on SNO at the far edge, requiring low latency and high performance
- **Low latency technologies used**: Real-time kernel (RHCOS), CPU isolation, NUMA-aware topology management, huge pages, PTP (Precision Time Protocol)
- **Workload partitioning**: Splits CPUs into `reserved` (platform services: systemd, CRI-O, kubelet) and `isolated` (application workloads) sets. Reserved and isolated sets must NOT overlap. All non-isolated CPUs must be reserved.
- **Workload partitioning can only be enabled at install time** — it cannot be enabled or disabled post-installation. CPU assignments can be changed later via PerformanceProfile CR (causes reboot).
- **Container mount namespace**: A MachineConfig that places Kubernetes-specific mount points in a separate namespace from the host OS, reducing the platform management footprint
- **SCTP (Stream Control Transmission Protocol)**: Key protocol for RAN applications, enabled via MachineConfig that loads the `sctp` kernel module
- **rcu_normal**: Set to 1 after startup to improve kernel latency for vDU applications (disables `rcu_expedited`)
- **Disk encryption with TPM**: Uses PCR 1 (UEFI state) and PCR 7 (secure boot state) to bind encryption keys. Technology Preview feature.
- **BMC (Baseboard Management Controller)**: Required when booting with virtual media

## Commands and Syntax

**Enable workload partitioning in SiteConfig CR:**
```yaml
apiVersion: ran.openshift.io/v1
kind: SiteConfig
metadata:
  name: "<site_name>"
  namespace: "<site_name>"
spec:
  baseDomain: "example.com"
  cpuPartitioningMode: AllNodes  # enables workload partitioning for all nodes
```

**Verify CPU pinning after workload partitioning:**
```bash
oc debug node/example-sno-1
# Then inside debug shell:
pgrep ovn | while read i; do taskset -cp $i; done    # check OVN pinning
pgrep systemd | while read i; do taskset -cp $i; done # check systemd pinning
```

**Enable SCTP via MachineConfig:**
- Clear the blacklist: `/etc/modprobe.d/sctp-blacklist.conf` (empty file)
- Load module: `/etc/modules-load.d/sctp-load.conf` (contains `sctp`)

**vCPU calculation with SMT/Hyper-Threading:**
```
(threads per core x cores) x sockets = vCPUs
```

## Relationships

- **SiteConfig CR** drives cluster installation and enables workload partitioning (`cpuPartitioningMode`) and disk encryption (`diskEncryption`)
- **PerformanceProfile CR** defines the specific `isolated` and `reserved` CPU sets used by workload partitioning
- **MachineConfig CRs** are applied at install time via the ZTP pipeline's `extraManifests` mechanism
- **PolicyGenerator / PolicyGentemplate CRs** can alternatively specify the `reserved` CPU field for workload partitioning (GA in OCP 4.14)
- **GitOps ZTP pipeline** orchestrates deployment from hub cluster to managed SNO clusters
- **Hub cluster connectivity**: Bi-directional between hub ZTP container and target BMC; both hub and managed cluster must resolve each other's API and `*.apps` hostnames

## Exam-Relevant Points

- **Minimum hardware for vDU SNO**: 4-8 vCPU, 32GB RAM, 120GB storage
- **Firmware must be set to UEFI boot mode** with hard drive first in boot sequence
- **SR-IOV and VT-d must be enabled** in firmware for bare-metal environments
- **Workload partitioning is install-time only** — cannot be enabled post-install
- **`cpuPartitioningMode: AllNodes`** is the SiteConfig field that enables workload partitioning
- **Reserved and isolated CPU sets must not overlap**; all non-isolated CPUs must be reserved
- **SCTP** is enabled by loading the kernel module via MachineConfig (important for RAN/telecom)
- **Disk encryption with TPM** uses PCR 1 (UEFI) and PCR 7 (secure boot) — Technology Preview
- **Container mount namespace MachineConfig** reduces platform footprint by isolating Kubernetes mounts
- **Kubelet tuning**: `OPENSHIFT_MAX_HOUSEKEEPING_INTERVAL_DURATION=60s`, `OPENSHIFT_EVICTION_MONITORING_PERIOD_DURATION=30s`, `--housekeeping-interval=30s`
- **Package C-State should be C0/C1**, with C1E and Processor C6 disabled for low latency
- **Hardware P-States disabled**, Intel Turbo Boost enabled, Energy Efficient Turbo disabled

