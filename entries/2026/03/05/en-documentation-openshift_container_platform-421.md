---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21
source: sources/en-documentation-openshift_container_platform-421.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:02

## Overview
This is the top-level documentation landing page for **OpenShift Container Platform (OCP) 4.21**, organizing all product documentation into major categories: Discover, Install, Update/Migrate, Configure, Networking, Security, Develop, Virtualization, AI, Edge Computing, CI/CD, Observability, Integration, and API Reference. It serves as the master index for the entire OCP 4.21 documentation set.

## Key Concepts
- **OCP 4.21** is the current release covered; documentation spans versions from 3.0 through 4.21
- The platform supports installation on a wide range of infrastructure: AWS, Azure, Azure Stack Hub, Google Cloud, IBM Cloud, IBM Z/LinuxONE, IBM Power, Nutanix, OpenStack, Alibaba Cloud, Oracle (Database Appliance, Distributed Cloud, Edge Cloud), VMware vSphere, bare metal, and "any platform"
- **Single Node OpenShift (SNO)** and **Two Node OpenShift** are supported deployment topologies
- **Disconnected environments** have dedicated documentation — a distinct operational mode for air-gapped clusters
- **Hosted control planes** is a first-class configuration topic (HyperShift)
- **OpenShift Virtualization** has its own dedicated section and separate release notes
- **OLM v1** (Operator Lifecycle Manager) is referenced under "Extensions" — indicating the transition from OLM v0
- **Observability stack** includes: Monitoring, Logging, Network Observability, Power Monitoring, Cluster Observability Operator, OpenTelemetry, and Distributed Tracing
- **CI/CD options**: Builds via Shipwright, Builds via BuildConfig, GitOps, Pipelines, Jenkins
- **AI workloads** have a dedicated documentation section (new capability area)
- **OpenShift Lightspeed** appears under Integration (AI assistant for OpenShift)
- **Installation methods**: Assisted Installer (on-premise), Agent-based Installer (on-premise), IPI/UPI (cloud/bare metal)

## Commands and Syntax
No specific commands on this page — it is a navigation index. Key documentation paths to note:
- Installation overview → platform-specific install guides → installation configuration → validation/troubleshooting
- Post-install: Postinstallation configuration (Day 2 operations)
- Upgrade path: Updating clusters, Migration Toolkit for Containers (MTC), v3→v4 migration

## Relationships
- **Installation** feeds into **Postinstallation configuration** (Day 2 ops)
- **Machine management** and **Machine configuration** relate to **Nodes** and **Scalability and performance**
- **Networking** is split across: overview, operators, security, multiple networks, hardware networks, OVN-Kubernetes, ingress/load balancing, configuration, advanced, and NMState
- **Storage** connects to CSI drivers and the Storage APIs
- **Operators** and **Extensions (OLM v1)** are separate but related sections
- **Observability** encompasses monitoring, logging, tracing, and network observability as sub-domains
- **Service Mesh** sits under Integration, linking to networking and observability
- **etcd** is a standalone configuration topic, critical to cluster health and backup/restore

## Exam-Relevant Points
- Know the **supported installation platforms** — especially the distinction between IPI (installer-provisioned) and UPI (user-provisioned) infrastructure
- **Assisted Installer** vs **Agent-based Installer** — both are on-premise methods but serve different use cases
- **Single Node OpenShift** and **Two Node OpenShift** are distinct supported topologies
- **Disconnected/air-gapped** environments have dedicated tooling and documentation
- **Day 2 operations** = postinstallation configuration (a key exam concept)
- **OVN-Kubernetes** is the default/primary network plugin
- **Cluster upgrade** process is a dedicated topic (Updating clusters)
- **Migration Toolkit for Containers (MTC)** is the tool for migrating workloads between clusters or from v3→v4
- **etcd** management (backup, restore, encryption) is a standalone concern
- **Builds using BuildConfig** vs **Builds using Shipwright** — two distinct build systems
- The observability stack components: **Monitoring** (Prometheus-based), **Logging**, **Distributed Tracing**, **Network Observability Operator**, and **Cluster Observability Operator**
- **Hosted control planes** (HyperShift) is a supported cluster management model
- **OpenShift Sandboxed Containers** uses Kata Containers for enhanced workload isolation
- **Windows Container Support** is available for running Windows workloads on OCP

