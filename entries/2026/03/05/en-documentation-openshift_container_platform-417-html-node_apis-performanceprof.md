---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis/performanceprofile-performance-openshift-io-v2
source: sources/en-documentation-openshift_container_platform-417-html-node_apis-performanceprof.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:52

## Overview

The PerformanceProfile (`performance.openshift.io/v2`) is a cluster-scoped custom resource that defines performance tuning parameters for OpenShift nodes. It configures CPU isolation, hugepages, real-time kernel, NUMA topology, network device tuning, and workload hints to optimize nodes for latency-sensitive and high-performance workloads.

## Key Concepts

- **CPU Isolation Model**: CPUs are divided into `isolated` (for application workloads, minimal OS interference) and `reserved` (for OS/kubelet housekeeping). Both fields are **required**. Their union should cover all online CPUs.
- **Offlined CPUs**: CPUs can be set offline entirely via `cpu.offlined`.
- **Shared CPUs**: A set of CPUs shared among guaranteed workloads needing additional non-exclusive CPUs alongside their isolated ones.
- **`balanceIsolated`**: Defaults to `true`. Setting to `false` makes isolated CPUs static (no load balancing), offering most predictable performance but requiring apps to pin threads explicitly.
- **`globallyDisableIrqLoadBalancing`**: Defaults to `false`. When `true`, disables IRQ load balancing globally for isolated CPUs. When `false`, per-pod control is available via `irq-load-balancing.crio.io` annotations.
- **HugePages**: Supports multiple sizes simultaneously (e.g., 1G and 2M). **Warning**: Setting `defaultHugepagesSize` to 1G removes all 2M hugepage folders, making 2M configuration impossible.
- **HugePage NUMA pinning**: `node` field on a hugepage entry pins allocation to a specific NUMA node; omitting it distributes pages equally across NUMA nodes.
- **Real-Time Kernel**: Enabled via `realTimeKernel.enabled: true`. RT kernel packages are **not installed** unless this section is set.
- **NUMA Topology Policy**: `topologyPolicy` under `.spec.numa` — operator defaults to `best-effort`.
- **WorkloadHints**: Four boolean hints — `realTime` (default true), `highPowerConsumption` (default false), `perPodPowerManagement` (default false), `mixedCpus` (default false). **`highPowerConsumption` and `perPodPowerManagement` cannot be enabled together.**
- **Hardware Tuning**: Sets CPU frequencies — `isolatedCpuFreq` (minimum for isolated) and `reservedCpuFreq` (maximum for reserved).
- **Network Tuning**: `userLevelNetworking` sets network device queue sizes to match reserved CPU count. Devices can be filtered by name, vendor ID, or device ID.
- **Node Selector**: Required. Expected format `<domain>/<role>: ""` to auto-derive `machineConfigLabel` and `machineConfigPoolSelector` defaults.
- **Label Defaults**: `machineConfigLabel` and `machineConfigPoolSelector` both default to `machineconfiguration.openshift.io/role=<role from nodeSelector>`.
- **Status** exposes: `conditions` (reconciliation state), `runtimeClass` (auto-created RuntimeClass name), and `tuned` (reference to generated Tuned CR).

## Commands and Syntax

```yaml
apiVersion: performance.openshift.io/v2
kind: PerformanceProfile
metadata:
  name: example-performanceprofile
spec:
  nodeSelector:
    node-role.kubernetes.io/worker-cnf: ""
  cpu:
    isolated: "2-31,34-63"
    reserved: "0-1,32-33"
    offlined: ""
    balanceIsolated: false
  hugepages:
    defaultHugepagesSize: 1G
    pages:
      - size: 1G
        count: 16
        node: 0
  realTimeKernel:
    enabled: true
  numa:
    topologyPolicy: "single-numa-node"
  workloadHints:
    realTime: true
    highPowerConsumption: false
    perPodPowerManagement: false
  net:
    userLevelNetworking: true
    devices:
      - interfaceName: "eth*"
  additionalKernelArgs:
    - "nmi_watchdog=0"
```

**API Endpoints:**
- `GET/POST/DELETE /apis/performance.openshift.io/v2/performanceprofiles` — list/create/delete collection
- `GET/PUT/PATCH/DELETE /apis/performance.openshift.io/v2/performanceprofiles/{name}` — CRUD on specific profile
- `GET/PUT/PATCH /apis/performance.openshift.io/v2/performanceprofiles/{name}/status` — status subresource

## Relationships

- **MachineConfigPool**: PerformanceProfile targets nodes via `nodeSelector` and generates MachineConfigs labeled to match the MCP's `machineConfigSelector`.
- **Tuned Operator**: The controller generates a `Tuned` CR (referenced in `.status.tuned`) to apply sysctl/kernel tuning.
- **RuntimeClass**: A `RuntimeClass` is auto-created (name in `.status.runtimeClass`) for pods needing performance-tuned runtime.
- **KubeletConfig**: The operator creates `KubeletConfig` resources using `machineConfigPoolSelector`.
- **CRI-O Annotations**: Per-pod IRQ and CPU quota control via `irq-load-balancing.crio.io` and `cpu-quota.crio.io` annotations.
- **Node Tuning Operator (NTO)**: PerformanceProfile is managed by the Performance Addon Operator (now part of NTO).
- **CPU Manager**: Works with Kubernetes CPU Manager; isolated CPUs are where the CPU manager places guaranteed pod containers.

## Exam-Relevant Points

- **Required fields**: `spec.cpu` (with `isolated` and `reserved`) and `spec.nodeSelector` are mandatory.
- **CPU union rule**: Reserved + Isolated should equal all online CPUs for guaranteed workload placement.
- **`balanceIsolated` defaults to `true`**; set to `false` for most predictable latency.
- **`globallyDisableIrqLoadBalancing` defaults to `false`**.
- **1G default hugepage size removes 2M folders** — this is a destructive, non-reversible node-level side effect.
- **`highPowerConsumption` and `perPodPowerManagement` are mutually exclusive**.
- **`realTime` workload hint defaults to `true`**; all others default to `false`.
- **RT kernel is NOT installed unless `realTimeKernel.enabled: true`** is explicitly set.
- **NUMA `topologyPolicy` defaults to `best-effort`** when TopologyManager is enabled.
- **`nodeSelector` format** must be `<domain>/<role>: ""` for automatic label derivation.
- **API group**: `performance.openshift.io/v2` (v2, not v1).
- **Network device queue count** is set equal to `CPU.Reserved` count when `userLevelNetworking` is enabled.

