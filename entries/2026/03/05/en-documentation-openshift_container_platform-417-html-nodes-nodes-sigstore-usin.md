---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/nodes-sigstore-using
source: sources/en-documentation-openshift_container_platform-417-html-nodes-nodes-sigstore-usin.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:55

## Overview
This page introduces the sigstore project integration with OpenShift Container Platform 4.17, which enhances supply chain security by enabling developers to sign container images and administrators to verify those signatures at scale.

## Key Concepts
- **sigstore project**: An open-source project for signing and verifying software artifacts, integrated with OpenShift to improve supply chain security
- **Key-less signing**: sigstore ties identity to OpenID Connect (OIDC) identity through the Fulcio certificate authority, eliminating the need for traditional key management
- **Fulcio**: The certificate authority component of sigstore that enables key-less signing via OIDC identity
- **Rekor**: A sigstore component that records signature metadata to an immutable, tamper-resistant ledger (transparency log)
- **Co-located signatures**: Signatures can be stored in the same container registry as the build images — no second server required
- **Supply chain security**: sigstore addresses the problem of verifying that container images are authentic and untampered

## Commands and Syntax
No specific commands or configuration syntax were included in this page (it is an introductory/overview section).

## Relationships
- **Container image security**: Relates to image signature verification policies and container runtime trust
- **OIDC identity**: Ties into OpenShift's OAuth/identity provider infrastructure
- **Container registries**: Signatures are stored alongside images in the registry
- **Supply chain security**: Connects to broader topics like image content policies, admission controllers, and trusted image sources
- **Nodes chapter**: This is part of the Nodes documentation, indicating sigstore verification happens at the node/container runtime level

## Exam-Relevant Points
- sigstore enables **key-less signing** using OIDC identity via **Fulcio** (no need to manage signing keys)
- **Rekor** provides an immutable, tamper-resistant ledger for signature metadata
- Signatures are stored **in the same registry** as images — no separate signature server needed
- sigstore addresses **supply chain security** for container images in OpenShift
- The three core sigstore components to remember: **Fulcio** (CA/signing), **Rekor** (transparency log), and **cosign** (signing/verification tool, implied)

