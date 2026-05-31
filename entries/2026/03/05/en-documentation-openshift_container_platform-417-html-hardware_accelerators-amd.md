---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_accelerators/amd-gpu-operator
source: sources/en-documentation-openshift_container_platform-417-html-hardware_accelerators-amd.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:19

## Overview
The AMD GPU Operator enables AMD Instinct GPU accelerators within OpenShift Container Platform clusters, providing hardware-accelerated computing for machine learning, Generative AI, and GPU-accelerated workloads. It integrates with Red Hat OpenShift AI to improve performance and cost efficiency for AI/ML applications.

## Key Concepts
- **AMD GPU Operator** — an Operator that enables AMD Instinct GPU accelerators in OpenShift clusters
- **AMD Instinct accelerators** — AMD's data center GPU line (e.g., MI210) used for AI/ML workloads
- **ROCm** — AMD's open-source GPU computing platform; `rocminfo` is its diagnostic tool
- Hardware acceleration minimizes CPU processing and memory usage, improving application speed and bandwidth
- The Operator is installed as a **community release** (not a Red Hat-certified Operator)

## Commands and Syntax
**Installation prerequisites (in order):**
1. Install the Node Feature Discovery (NFD) Operator
2. Install the Kernel Module Management (KMM) Operator
3. Install the AMD GPU Operator via OLM

**Testing with rocminfo pod:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: rocminfo
spec:
  containers:
  - image: docker.io/rocm/pytorch:latest
    name: rocminfo
    command: ["/bin/sh","-c"]
    args: ["rocminfo"]
    resources:
      limits:
        amd.com/gpu: 1
      requests:
        amd.com/gpu: 1
  restartPolicy: Never
```

```bash
oc create -f rocminfo.yaml
oc logs rocminfo | grep -A5 "Agent"
oc delete -f rocminfo.yaml
```

**GPU resource name:** `amd.com/gpu` (used in resource requests/limits)

## Relationships
- **Node Feature Discovery Operator** — prerequisite; detects hardware features on nodes
- **Kernel Module Management (KMM) Operator** — prerequisite; manages kernel modules needed for GPU drivers
- **Red Hat OpenShift AI** — downstream consumer; uses GPU acceleration for AI/ML workloads
- **Hardware Accelerators** — parent topic category covering GPU/accelerator enablement
- Comparable to the **NVIDIA GPU Operator** but for AMD hardware

## Exam-Relevant Points
- Installation requires **three Operators in sequence**: NFD → KMM → AMD GPU Operator
- The GPU resource identifier is `amd.com/gpu` (set in both `limits` and `requests`)
- The AMD GPU Operator is a **community release**, not a Red Hat-supported Operator
- `rocminfo` is the diagnostic command to verify GPU detection (analogous to `nvidia-smi`)
- The `gfx90a` architecture identifier corresponds to AMD Instinct MI210
- Testing uses the `docker.io/rocm/pytorch:latest` container image

