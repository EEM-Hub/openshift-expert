---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_accelerators/nvidia-gpu-architecture
source: sources/en-documentation-openshift_container_platform-417-html-hardware_accelerators-nvi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:19

## Overview

This page describes the NVIDIA GPU architecture and enablement within OpenShift Container Platform 4.17. It covers how the NVIDIA GPU Operator manages GPU software components, the various deployment scenarios (bare metal, virtualization, vSphere, KVM, cloud, edge), GPU sharing/concurrency methods (time-slicing, MIG, vGPU, MPS, CUDA streams), and key NVIDIA GPU features available in OpenShift.

## Key Concepts

- **NVIDIA GPU Operator** manages the full lifecycle of NVIDIA software components: drivers (CUDA), Kubernetes device plugin, NVIDIA Container Toolkit, GPU Feature Discovery (GFD), and DCGM-based monitoring. Supported **only by NVIDIA**, not Red Hat.
- **Node Feature Discovery (NFD)** Operator is a prerequisite — it labels nodes with hardware-specific attributes; GPU Feature Discovery builds on NFD to auto-label GPU nodes.
- **GPU passthrough** gives a VM or container direct access to physical GPU hardware.
- **Multi-Instance GPU (MIG)** splits a single GPU into up to **7 independent instances**, each with dedicated compute and memory. Requires **NVIDIA Ampere architecture or newer** (A100, A30). GPU Operator 1.7.0+ supports MIG.
- **Time-slicing** interleaves multiple CUDA workloads on overloaded GPUs. No memory or fault isolation between replicas (unlike MIG). Can be configured cluster-wide or per-node.
- **CUDA Multi-Process Service (MPS)** allows multiple CUDA processes to share a single GPU in parallel, enabling overlapping of kernel and memory operations.
- **vGPU** allows VMs to share a single physical GPU via virtual GPU instances. Best choice for VM-based deployments.
- **Worker nodes with GPUs must have all GPUs of the same type** — mixing GPU models on a single node is not supported by the NVIDIA Device Plugin.
- **Cluster sizing**: 1 node (SNO) or 3+ nodes required. **Two-node clusters are not supported.**
- **vSphere vGPU limits**: vSphere 7.0 = max 4 vGPU/VM; vSphere 8.0 = max 8 vGPU/VM. vSphere 8.0 added support for heterogeneous profiles per VM.
- **KVM** allows different GPU types across the server (assigned to different VMs), but each individual Kubernetes node must have the same GPU type.

## Commands and Syntax

No specific CLI commands are covered on this page. The prerequisites reference:
- `oc` CLI must be installed
- `cluster-admin` access required
- NFD Operator installed with a `nodefeaturediscovery` CR instance created

GPU time-slicing configuration is applied via:
- Cluster-wide default configuration
- Node-specific configurations via node labels
- Or a combination of both approaches

## Relationships

- **NFD Operator** → prerequisite for GPU Feature Discovery → prerequisite for GPU Operator
- **OpenShift Virtualization** → integrates with GPU Operator for GPU-accelerated VMs (passthrough or vGPU)
- **NVIDIA AI Enterprise** → supported on OCP via bare metal/vSphere passthrough or vSphere vGPU
- **Cloud Service Providers (AWS/Azure/GCP)** → fully managed (ROSA, ARO, OSD) or self-managed deployments with GPU instances
- **Red Hat Device Edge / MicroShift** → supports GPU passthrough for edge workloads
- **GPU Monitoring Dashboard** → displays GPU metrics (utilization, power, temperature) on the OCP web console Observe page

## Exam-Relevant Points

- The NVIDIA GPU Operator is supported **only by NVIDIA**, not by Red Hat.
- NFD Operator must be installed **before** the GPU Operator.
- **MIG requires Ampere architecture** (A100, A30); supports up to **7 independent GPU instances**.
- **Time-slicing has no memory or fault isolation**; MIG provides full isolation.
- A single node **cannot mix GPU types** (e.g., one A100 + one T4 is unsupported).
- **Two-node clusters are not supported** — must be 1 (SNO) or 3+.
- GPU sharing recommendation matrix:
  - Bare metal → MIG (no vGPU available)
  - VMs → vGPU
  - Older cards without MIG on bare metal → time-slicing
  - Bare metal with OpenShift Virtualization + multiple GPUs → passthrough for VMs, time-slicing for containers
- vSphere 7.0 max 4 vGPU/VM vs. vSphere 8.0 max 8 vGPU/VM.
- Fully managed OCP on cloud: **ROSA** (AWS), **Azure Red Hat OpenShift** (Azure), **OpenShift Dedicated** (GCP).
- GPU instances on CSPs must match NVIDIA AI Enterprise supported GPU list (T4, V100, A100, etc.).

