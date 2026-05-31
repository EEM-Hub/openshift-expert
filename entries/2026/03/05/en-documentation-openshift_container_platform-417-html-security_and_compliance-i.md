---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_and_compliance/index
source: sources/en-documentation-openshift_container_platform-417-html-security_and_compliance-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:46

## Overview
This is the landing page for the **Security and compliance** section of OpenShift Container Platform 4.17 documentation. It serves as an index for topics covering container security, certificate configuration, and encryption to help secure OpenShift clusters.

## Key Concepts
- **Container security** — securing the container runtime, images, and workloads running on OCP
- **Certificate management** — configuring and managing TLS/SSL certificates across the platform
- **Encryption** — enabling encryption for data at rest and in transit to protect cluster communications and storage
- This is a top-level documentation category, meaning security and compliance is treated as a first-class concern in OCP architecture

## Commands and Syntax
No specific commands on this landing page — it serves as a navigation hub to subtopics (container security, certificates, encryption, compliance operators, etc.).

## Relationships
- **Cluster administration** — security configuration is part of day-2 cluster operations
- **Networking** — TLS certificates and encryption tie directly to ingress, API server, and service mesh configuration
- **Installation** — some security decisions (e.g., FIPS mode, encryption) must be made at install time
- **Authentication and authorization** — related but typically covered under a separate section (identity providers, RBAC)
- **Compliance Operator** — likely a subtopic for automated compliance scanning (CIS benchmarks, NIST, PCI-DSS)

## Exam-Relevant Points
- Security and compliance is a distinct domain in OCP certification — expect questions on certificates, encryption, and container security practices
- Know that OCP addresses security at multiple layers: container, platform, and cluster
- Certificate management (custom certs, cert rotation, API server certs) is a frequently tested area
- Encryption topics include etcd encryption and network encryption (IPsec/WireGuard with OVN-Kubernetes)
- FIPS compliance mode is an install-time decision and cannot be enabled post-install

