---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/release_notes/ocp-4-17-release-notes
source: sources/en-documentation-openshift_container_platform-417-html-release_notes-ocp-4-17-re.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:38

## Overview
This page covers the OpenShift Container Platform 4.17 release notes, detailing the platform version built on Kubernetes 1.30 with CRI-O runtime. It describes new features, enhancements, deprecated functionality, bug fixes, and known issues across installation, networking, storage, security, edge computing, and operator lifecycle management.

## Key Concepts

- **OCP 4.17 uses Kubernetes 1.30** with CRI-O runtime
- **RHEL support**: Supported on RHEL 8.8+; RHCOS 4.17 required for control plane nodes
- **RHEL compute nodes are deprecated** as of OCP 4.16 and will be removed in a future release
- **Support lifecycle**: Odd-numbered releases (like 4.17) have **18-month support** across x86_64, aarch64, ppc64le, s390x
- **FIPS compliance**: OCP is designed for FIPS; core components use RHEL crypto libraries submitted for FIPS 140-2/140-3 validation (x86_64, ppc64le, s390x only)
- **Operator life cycle classifications** (introduced in 4.14): Platform Aligned, Platform Agnostic, Rolling Stream
- **OLM v1 (Technology Preview)**: CRD upgrade safety checks, single object ownership, dedicated service account required, HTTPS for catalogd; cannot authenticate private registries (known issue OCPBUGS-36364)
- **OLM v1 extension requirements**: Must use `registry+v1` bundle format, `AllNamespaces` install mode, no webhooks, no dependency declarations
- **Cluster Resource Override Operator**: Now uses Deployment (was DaemonSet); pods can be moved to infrastructure nodes
- **Insights Operator enhancements**: Rapid Recommendations for dynamic remote rule configuration; detects deprecated OpenShift SDN usage
- **OpenShift SDN deprecated**: Insights Operator now detects pods/namespaces using deprecated OpenShift SDN CNI plugin

## Commands and Syntax

**Rapid Recommendations endpoint configuration:**
```yaml
conditionalGathererEndpoint: https://console.redhat.com/api/gathering/v2/%s/gathering_rules
```

**Cluster access:**
- Clusters deployed via https://console.redhat.com/openshift (Red Hat OpenShift Cluster Manager)

## Relationships

- **Kubernetes 1.30**: Underlying orchestration layer for OCP 4.17
- **RHCOS/RHEL**: OS layer; RHCOS mandatory for control plane, RHEL (deprecated) or RHCOS for compute
- **OLM v1 vs existing OLM**: OLM v1 is separate Technology Preview; does not support `OperatorConditions` API from existing OLM
- **GitOps ZTP**: Used for edge computing deployments — manages host firmware settings, IPsec encryption, disk encryption with TPM/PCR, image-based upgrades
- **IBM Z/Power**: Extensive support matrix with specific supported/unsupported features; EUS extended to these platforms starting OCP 4.14
- **Image-based installation**: Streamlines SNO deployment at far edge, including disconnected environments
- **Insights Operator → console.redhat.com**: Collects data and retrieves gathering rules dynamically

## Exam-Relevant Points

- **OCP 4.17 = Kubernetes 1.30** — know the version mapping
- **Control plane must run RHCOS**; compute can be RHCOS or RHEL (but RHEL is deprecated)
- **18-month support for odd-numbered releases** (4.17); even-numbered releases are EUS
- **FIPS support**: Only on x86_64, ppc64le, s390x (NOT aarch64)
- **OLM v1 is Technology Preview** — cannot authenticate private registries, requires `AllNamespaces` install mode, no webhooks
- **Operator lifecycle classifications**: Platform Aligned, Platform Agnostic, Rolling Stream (since 4.14)
- **Cluster Resource Override Operator** now uses Deployment instead of DaemonSet
- **OpenShift SDN is deprecated** — migration to OVN-Kubernetes expected
- **IBM Z/Power**: OpenShift Virtualization is **unsupported**; PTP hardware is **unsupported**; Hosted control planes is **Technology Preview**
- **EUS extended to IBM Power and IBM Z** starting OCP 4.14
- **Image-based upgrades** at scale use `ImageBasedGroupUpgrade` API on the hub cluster
- **Disk encryption with TPM/PCR** is Technology Preview for edge deployments

