---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform
source: sources/en-documentation-openshift_container_platform.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:03

## Overview
This is the top-level documentation landing page for OpenShift Container Platform (OCP) 4.21. It serves as a comprehensive table of contents organizing all product documentation into major categories: installation, configuration, networking, security, development, observability, virtualization, CI/CD, edge computing, AI workloads, and API references. It reveals the full scope and structure of the platform.

## Key Concepts
- **OCP 4.21** is the current documented release; the platform has a long version history stretching back to 3.x
- The documentation is organized into **lifecycle phases**: Discover → Install → Configure → Develop → Extend → Observe → Support
- **Installation targets** span a massive range: AWS, Azure, GCP, IBM Cloud, IBM Z/LinuxONE, IBM Power, Nutanix, OpenStack, VMware vSphere, Alibaba Cloud, Oracle (ODA, Distributed Cloud, Edge Cloud), bare metal, single-node, two-node, and "any platform"
- **Two installer types** for on-premise: Assisted Installer and Agent-based Installer
- **Disconnected environments** have their own dedicated documentation section — a first-class deployment model
- **Hosted control planes** are a distinct configuration topic (decoupled control planes from worker nodes)
- **OpenShift Virtualization** has its own landing page, release notes, and networking section — treated as a major sub-product
- **OLM v1** (Operator Lifecycle Manager) is the current extension mechanism, referenced under "Extensions"
- **Two build systems** coexist: Shipwright (newer, extensible) and BuildConfig (legacy)
- **Observability stack** includes: Monitoring, Logging, Network Observability, Distributed Tracing, OpenTelemetry, Power Monitoring, and Cluster Observability Operator
- **AI workloads** have a dedicated section — reflects the platform's positioning for ML/AI use cases
- **OpenShift Lightspeed** is an AI assistant integration for OpenShift

## Commands and Syntax
No commands on this page — it is a navigation/index page only.

## Relationships
- **Installation → Installation Configuration → Postinstallation Configuration** forms the deployment lifecycle
- **Nodes ↔ Machine Management ↔ Machine Configuration** form the compute management layer
- **Networking Overview → Networking Operators → OVN-Kubernetes → Network Security → Ingress** form the networking stack hierarchy
- **Operators ↔ Extensions (OLM v1)** — Operators are the extension mechanism
- **Storage** connects to both infrastructure (installation) and workloads (development)
- **Migration Toolkit for Containers** bridges v3→v4 migration and cluster-to-cluster migration
- **etcd** is broken out as its own configuration topic, reflecting its criticality to cluster state
- **Service Mesh** is categorized under Integration, not Networking
- **CI/CD** encompasses Builds (Shipwright + BuildConfig), Pipelines, GitOps, and Jenkins

## Exam-Relevant Points
- Know the **supported installation platforms** — the list is extensive and frequently tested
- **Single-node OpenShift (SNO)** and **Two-node clusters** are distinct deployment topologies with their own docs
- **Disconnected/air-gapped environments** are a major exam topic — they have dedicated documentation
- **Two on-premise installers**: Assisted Installer vs. Agent-based Installer — know when to use each
- **OVN-Kubernetes** is the default/primary network plugin (has its own section)
- **Day 2 operations** = Postinstallation configuration
- **etcd** has its own section — expect questions about etcd backup, restore, and redundancy
- **OLM v1** is the current operator lifecycle management — distinct from legacy OLM
- **Builds using BuildConfig** vs **Builds using Shipwright** — two distinct build paradigms
- The observability stack components (Monitoring, Logging, Tracing, Network Observability) are separate — know which operator/component handles what
- **Hosted control planes (HCP)** — a newer topology where control planes run as pods on a management cluster
- **Windows Container Support** exists as an integration — OpenShift can run Windows workloads
- **Kubernetes NMState** is used for node network configuration management

