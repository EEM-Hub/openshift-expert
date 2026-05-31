---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/architecture/about-the-multicluster-engine-for-kubernetes-operator
source: sources/en-documentation-openshift_container_platform-417-html-architecture-about-the-mu.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:21

## Overview
The multicluster engine for Kubernetes Operator addresses the challenge of managing the lifecycle of multiple Kubernetes clusters at scale. It provides full lifecycle management for OpenShift Container Platform clusters and partial lifecycle management for other Kubernetes distributions. It is available either as a standalone operator included with OpenShift Container Platform / OpenShift Kubernetes Engine subscriptions, or as part of Red Hat Advanced Cluster Management for Kubernetes (RHACM).

## Key Concepts
- **Multicluster engine Operator**: An operator for managing the lifecycle of a fleet of Kubernetes clusters at scale
- **Two delivery modes**: Standalone operator (included with OCP subscription) or as part of RHACM
- **Delivered separately** from the core OCP payload — must be installed after deploying OCP
- **Full lifecycle management** for managed OCP clusters; **partial lifecycle** for other Kubernetes distributions
- **RHACM relationship**: Multicluster engine is an integral part of RHACM and is enabled by default when RHACM is installed

## Commands and Syntax
No specific CLI commands are documented on this page. Installation is referenced via the RHACM documentation: "Installing and upgrading multicluster engine operator."

## Key Capabilities (when enabled on OCP)
- **Hosted control planes** (based on HyperShift): Operate OCP clusters in a hyperscale manner with centralized hosted control planes
- **Hive**: Provisions self-managed OCP clusters to the hub and performs initial cluster configuration
- **klusterlet agent**: Registers managed clusters to the hub
- **Infrastructure Operator**: Manages Assisted Service deployment for on-premise bare metal and vSphere OCP installations (including single-node OpenShift). Includes **GitOps Zero Touch Provisioning (ZTP)** for fully automated bare metal and vSphere provisioning using GitOps workflows
- **Open cluster management**: Provides resources for managing Kubernetes clusters

## Relationships
- **OpenShift Container Platform**: Multicluster engine runs on top of OCP and extends it with fleet management
- **Red Hat Advanced Cluster Management (RHACM)**: Multicluster engine is a subset of RHACM; RHACM provides additional capabilities beyond what multicluster engine alone offers
- **HyperShift**: The upstream project that hosted control planes are based on
- **Assisted Service / Infrastructure Operator**: Ties into bare metal and vSphere provisioning workflows
- **GitOps ZTP**: Integrates with the Infrastructure Operator for automated edge/bare metal deployments
- **Hive**: The provisioning component for self-managed clusters

## Exam-Relevant Points
- Multicluster engine is **included with OCP subscription** but **delivered separately** from the core payload — it must be explicitly installed
- It provides **full lifecycle** for OCP clusters but only **partial lifecycle** for non-OCP Kubernetes
- **Hosted control planes** (HyperShift-based) enable hyperscale cluster operations
- **Hive** provisions self-managed clusters; **klusterlet** registers managed clusters to the hub
- **Infrastructure Operator** handles bare metal and vSphere installations, including single-node OpenShift
- **GitOps ZTP** automates bare metal and vSphere cluster creation with GitOps workflows
- If you need capabilities **beyond** what multicluster engine provides, use **RHACM**
- Multicluster engine is **enabled by default** in RHACM

