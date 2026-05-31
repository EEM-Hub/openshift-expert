---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/ztp-vdu-configuration-reference
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-ztp-vdu-co.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:11

## Overview

This page covers how to validate that a single-node OpenShift (SNO) cluster is properly tuned and configured to run virtual distributed unit (vDU) application workloads. It details recommended BIOS/firmware settings, required Operators, kernel configuration, and a comprehensive checklist of verification commands to confirm the cluster meets vDU requirements.

## Key Concepts

- **vDU (virtual Distributed Unit)**: A telecom workload running on OpenShift that requires highly tuned, low-latency cluster configurations
- **Firmware tuning for vDU**: BIOS settings must prioritize performance over power savings — disable C-states (except C0/C1), disable Sub-NUMA Clustering, disable Energy Efficient Turbo, set CPU policy to Performance
- **Workload partitioning**: Isolates platform (management) workloads from application workloads using CPU pinning; configured via `cpuPartitioningMode` in `SiteConfig` CR (OCP 4.14+)
- **PerformanceProfile**: The central CR for configuring CPU isolation, hugepages, real-time kernel, and hardware tuning (CPU frequency)
- **Real-time kernel**: Always use the latest supported RT kernel; identifiable by `.rt` in version string
- **MachineConfig CRs** from `ztp-site-generate` container configure host-level settings (SCTP, kdump, SR-IOV, crun runtime, CRI-O cache wipe, chrony sync)
- **crun OCI runtime**: Enabled as the container runtime for vDU clusters
- **cgroups v1**: Enabled during cluster installation for vDU workloads
- **Chronyd must be disabled** on vDU cluster nodes (PTP is used instead for time sync)
- **Web console is disabled** (`managementState: Removed`) to reduce resource usage
- **Default OperatorHub sources are disabled** (`disableAllDefaultSources: true`)
- **Hardware P-States**: Can be enabled (OS-controlled power saving) or disabled (max performance); enable C-states and OS-controlled P-States for per-pod power management

## Commands and Syntax

**PerformanceProfile with kernel args and hardware tuning:**
```yaml
apiVersion: performance.openshift.io/v2
kind: PerformanceProfile
spec:
  additionalKernelArgs:
  - "rcupdate.rcu_normal_after_boot=0"
  - "efi=runtime"
  - "vfio_pci.enable_sriov=1"
  - "vfio_pci.disable_idle_d3=1"
  - "module_blacklist=irdma"
  cpu:
    isolated: "2-19,22-39"
    reserved: "0-1,20-21"
  hugepages:
    defaultHugepagesSize: 1G
    pages:
      - size: 1G
        count: 32
  realTimeKernel:
    enabled: true
  hardwareTuning:
    isolatedCpuFreq: 2500000
    reservedCpuFreq: 2500000
```

**Tuned CR (performance-patch):**
```yaml
apiVersion: tuned.openshift.io/v1
kind: Tuned
metadata:
  name: performance-patch
  namespace: openshift-cluster-node-tuning-operator
spec:
  profile:
    - name: performance-patch
      data: |
        [main]
        include=openshift-node-performance-openshift-node-performance-profile
        [scheduler]
        group.ice-ptp=0:f:10:*:ice-ptp.*
        group.ice-gnss=0:f:10:*:ice-gnss.*
        group.ice-dplls=0:f:10:*:ice-dplls.*
        [service]
        service.stalld=start,enable
        service.chronyd=stop,disable
```

**Validation commands:**
```bash
# Check OperatorHub disabled
oc get operatorhub cluster -o yaml

# Check CatalogSource workload partitioning annotations
oc get catalogsource -A -o jsonpath='{range .items[*]}{.metadata.name}{" -- "}{.metadata.annotations.target\.workload\.openshift\.io/management}{"\n"}{end}'

# Check namespace workload partitioning annotations
oc get namespaces -A -o jsonpath='{range .items[*]}{.metadata.name}{" -- "}{.metadata.annotations.workload\.openshift\.io/allowed}{"\n"}{end}'

# Check web console disabled
oc get consoles.operator.openshift.io cluster -o jsonpath="{ .spec.managementState }"

# Check RT kernel version from release
OCP_VERSION=$(oc get clusterversion version -o jsonpath='{.status.desired.version}{"\n"}')
DTK_IMAGE=$(oc adm release info --image-for=driver-toolkit quay.io/openshift-release-dev/ocp-release:$OCP_VERSION-x86_64)
podman run --rm $DTK_IMAGE rpm -qa | grep 'kernel-rt-core-' | sed 's#kernel-rt-core-##'

# Check running kernel on node
oc debug node/<node_name>
uname -r

# Check chronyd disabled
oc debug node/<node_name>
chroot /host
systemctl status chronyd

# Check PTP sync status
PTP_POD_NAME=$(oc get pods -n openshift-ptp -l app=linuxptp-daemon -o name)
oc -n openshift-ptp rsh -c linuxptp-daemon-container ${PTP_POD_NAME} pmc -u -f /var/run/ptp4l.0.config -b 0 'GET PORT_DATA_SET'
oc -n openshift-ptp rsh -c linuxptp-daemon-container ${PTP_POD_NAME} pmc -u -f /var/run/ptp4l.0.config -b 0 'GET TIME_STATUS_NP'

# Check SR-IOV config
oc get sriovnetworknodestates -n openshift-sriov-network-operator
```

**PTP clock health indicators:**
- `master_offset` should be between -100 and +100 ns
- `gmPresent` must be `true`
- `portState` should be `SLAVE` (synchronized to master)

## Relationships

- **GitOps ZTP pipeline**: Delivers the MachineConfig CRs and cluster configurations; firmware settings are NOT automated by ZTP
- **Node Tuning Operator (NTO)**: Manages PerformanceProfile and Tuned CRs; absorbed Performance Addon Operator functionality
- **PTP Operator**: Provides precision time synchronization, replacing chronyd
- **SR-IOV Network Operator**: Required for network function virtualization in vDU
- **Local Storage Operator**: Required for persistent storage on SNO
- **ClusterLogForwarder**: Forwards audit and infrastructure logs (e.g., to Kafka)
- **SiteConfig CR**: Configures workload partitioning mode (OCP 4.14+)
- **ztp-site-generate container**: Source of MachineConfig CRs applied to the cluster
- **driver-toolkit image**: Used to verify the correct RT kernel version ships with a release

## Exam-Relevant Points

- **Required Operators for vDU**: Node Tuning Operator, PTP Operator, SR-IOV Network Operator, OpenShift Logging Operator, Local Storage Operator
- **Firmware settings**: CPU Power Policy = Performance, C-States = C0/C1 only, Sub-NUMA Clustering = Disabled, UEFI = Enabled, Turbo Boost = Enabled, C1E = Disabled, Processor C6 = Disabled
- **Web console must be disabled** (`Removed`) for vDU clusters
- **Default OperatorHub sources must be disabled** (`disableAllDefaultSources: true`)
- **Chronyd is stopped and disabled**; PTP provides time synchronization
- **The Tuned CR `include` line must reference the associated PerformanceProfile name** using pattern `openshift-node-performance-${PerformanceProfile.metadata.name}`
- **CatalogSource resources need `PreferredDuringScheduling` workload partitioning annotation**; only a single annotated catalog source should exist in a properly configured vDU cluster
- **Additional (non-platform) Operators must NOT be annotated for workload partitioning**
- **stalld service must be enabled** in the Tuned CR for real-time workloads
- **`module_blacklist=irdma`** is a required kernel argument for vDU
- **`hardwareTuning`** in PerformanceProfile allows setting CPU frequencies for isolated and reserved cores (e.g., for FlexRAN)
- **Global SR-IOV and VT-d must be enabled in firmware** for bare-metal environments

