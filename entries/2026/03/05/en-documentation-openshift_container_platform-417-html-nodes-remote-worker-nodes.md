---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/remote-worker-nodes-on-the-network-edge
source: sources/en-documentation-openshift_container_platform-417-html-nodes-remote-worker-nodes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:56

## Overview
This page covers the architecture, challenges, and mitigation strategies for deploying OpenShift Container Platform clusters with remote worker nodes located at the network edge. It addresses how the cluster responds to network separation, power loss, and latency spikes, and describes strategies (daemon sets, static pods, Kubernetes zones, tolerations, worker latency profiles, and KubeletConfig tuning) to maintain cluster stability when remote nodes lose connectivity.

## Key Concepts
- **Remote worker nodes** combine on-premise control plane/worker nodes with worker nodes at other locations connected to the cluster
- Nodes send **heartbeats every 10 seconds** to the kube controller manager
- When heartbeats stop, the node is marked `Ready: Unknown` and tainted with `node.kubernetes.io/unreachable` (`NoExecute`); pods are scheduled for **eviction after 5 minutes** by default
- **Kubernetes automatically adds** tolerations for `unreachable` and `not-ready` with `tolerationSeconds=300` (5 min) to pods unless explicitly overridden
- **Daemon set pods** get default tolerations for `unreachable` and `not-ready` with **no** `tolerationSeconds` — meaning they are never evicted
- **Static pods** are automatically restarted by the kubelet when a node reboots, but cannot use Secrets or ConfigMaps
- **StatefulSet** pods remain in `Terminating` state during outages until the control plane acknowledges termination
- Pods requiring **persistent volumes cannot be migrated** across zones during network separation
- **Worker latency profiles** provide three predefined parameter sets to tune cluster reaction to latency (no manual tuning needed)
- The `node-monitor-grace-period` is **40 seconds** (not modifiable); after this period without heartbeat, the node is marked Unhealthy

## Commands and Syntax

**KubeletConfig for node status reporting:**
```yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: KubeletConfig
metadata:
  name: disable-cpu-units
spec:
  machineConfigPoolSelector:
    matchLabels:
      machineconfiguration.openshift.io/role: worker
  kubeletConfig:
    node-status-update-frequency:
      - "10s"
    node-status-report-frequency:
      - "1m"
```

**Kubernetes zone label on a node:**
```yaml
kind: Node
apiVersion: v1
metadata:
  labels:
    topology.kubernetes.io/region=east
```

**Pod tolerations to survive disconnection:**
```yaml
tolerations:
- key: "node.kubernetes.io/unreachable"
  operator: "Exists"
  effect: "NoExecute"
- key: "node.kubernetes.io/not-ready"
  operator: "Exists"
  effect: "NoExecute"
  tolerationSeconds: 600
```

**Installer-provisioned remote workers:** Set `virtualMediaViaExternalNetwork: true` in `install-config.yaml` (remote nodes cannot use PXE, must use virtual media).

## Relationships
- **Worker latency profiles** (separate topic) provide cluster-wide tuning for high-latency environments
- **Taints and tolerations** mechanism underpins all eviction behavior for remote nodes
- **DaemonSets, Deployments, StatefulSets** each behave differently during disconnection — workload type selection is critical
- **MachineConfig / KubeletConfig** operators control kubelet parameters on remote nodes
- **IPI bare metal installation** has specific subnet and DHCP configuration for remote workers
- **Kubernetes zones** (`topology.kubernetes.io/region`) tie into pod eviction rate logic

## Exam-Relevant Points
- Default pod eviction timeout after node becomes unreachable: **5 minutes** (`tolerationSeconds=300`)
- `node-monitor-grace-period` is **40 seconds** and **cannot be modified**
- Kubelet checks node status every **10 seconds** (`node-status-update-frequency`) and reports every **1 minute** (`node-status-report-frequency`)
- Kubernetes zone eviction behavior: **fully disrupted zone** (all nodes unhealthy) → no taint applied; **partially disrupted** (>55% unhealthy) → eviction rate reduced to **0.01 nodes/sec** (from default 0.1); requires **>3 zones** and **≥50 nodes**
- Daemon set pods are **never evicted** by default (tolerations have no `tolerationSeconds`)
- Static pods **cannot use Secrets or ConfigMaps**
- Remote worker nodes must use **virtual media** (not PXE) for IPI deployments
- **Ingress VIP must be placed on the control plane** for remote worker topologies
- Cross-cloud-provider remote workers are **not supported**
- StatefulSets do **not** restart during outages — pods stay in `Terminating`

