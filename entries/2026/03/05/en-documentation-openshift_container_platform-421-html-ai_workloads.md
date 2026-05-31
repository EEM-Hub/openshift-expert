---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/ai_workloads
source: sources/en-documentation-openshift_container_platform-421-html-ai_workloads.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:35

## Overview
This is the landing page for the AI workloads section of OpenShift Container Platform 4.21 documentation. It introduces the topic of running artificial intelligence (AI) workloads on an OpenShift cluster, with a focus on enabling large-scale AI training workloads to run reliably across multiple nodes.

## Key Concepts
- OpenShift Container Platform supports running **AI workloads** natively on the cluster
- Focus is on **large-scale AI training** workloads specifically
- Reliability **across nodes** is a key concern — implies distributed training scenarios
- This is a dedicated documentation section as of OCP 4.21, signaling AI workload support as a first-class platform capability

## Commands and Syntax
No specific commands or configuration syntax are provided on this index page. The actual procedures are in sub-pages.

## Relationships
- **Compute/Nodes**: AI workloads span multiple nodes, connecting to node management and scheduling
- **GPU/Accelerator support**: Large-scale AI training implies GPU operator and device plugin configuration
- **Networking**: Multi-node training requires high-performance networking (likely RDMA/GPUDirect)
- **Storage**: AI training requires high-throughput storage for datasets and checkpoints
- **Operators**: Likely depends on NVIDIA GPU Operator, Node Feature Discovery (NFD), and potentially the Network Operator for RDMA
- **Machine management**: Scaling GPU-enabled machine sets for AI workloads

## Exam-Relevant Points
- OpenShift Container Platform has dedicated support for AI workloads starting in recent versions
- AI training workloads are designed to run **across multiple nodes** (distributed training)
- Understanding that AI workload support is a platform-level concern (not just application-level) is important for architecture questions

