---
source_url: https://docs.redhat.com/en/documentation/openshift_sandboxed_containers/1.11
source: sources/en-documentation-openshift_sandboxed_containers-111.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:04

## Overview
OpenShift sandboxed containers 1.11 provides enhanced security and isolation for container workloads on Red Hat OpenShift Container Platform. It includes capabilities for deploying sandboxed containers, confidential containers leveraging trusted execution environments (TEEs), and a trust/attestation component called Red Hat build of Trustee.

## Key Concepts
- **Sandboxed containers**: Provide enhanced security and isolation for container workloads beyond standard Linux container isolation (uses Kata Containers under the hood)
- **Confidential containers**: Protect containers and their data by leveraging trusted execution environments (TEEs) — hardware-based isolation ensuring workload confidentiality
- **Red Hat build of Trustee**: Handles secure management and attestation of confidential container workloads — verifies that the execution environment is trustworthy before releasing secrets
- **Version 1.11** is the current documented release (other available versions: 1.4–1.10)

## Commands and Syntax
This is a top-level landing page; no specific commands are provided. The three main deployment guides are:
1. **Deploying Red Hat OpenShift sandboxed containers** — core installation and configuration
2. **Deploying confidential containers** — TEE-based confidential workloads
3. **Deploying Red Hat build of Trustee** — attestation infrastructure setup

## Relationships
- **OpenShift Container Platform**: Sandboxed containers is an add-on/operator that runs on top of OCP
- **Kata Containers**: The underlying runtime technology for sandboxed containers
- **Confidential computing / TEEs**: Confidential containers extend sandboxed containers with hardware-level encryption (e.g., AMD SEV, Intel TDX)
- **Trustee / Attestation**: Works alongside confidential containers to verify platform integrity before releasing secrets or keys
- **Node tuning / MachineConfig**: Sandboxed containers typically require specific node configuration (kernel modules, firmware)

## Exam-Relevant Points
- Sandboxed containers provide **workload isolation beyond standard container boundaries** — key differentiator from regular pods
- Confidential containers leverage **trusted execution environments (TEEs)** for data protection even from the infrastructure operator
- **Trustee** is the attestation component — it validates that the TEE is genuine before releasing sensitive material
- Sandboxed containers is a **separately versioned component** (1.11) from the core OCP version
- Three distinct deployment paths exist: standard sandboxed, confidential, and Trustee — each addresses different security requirements

