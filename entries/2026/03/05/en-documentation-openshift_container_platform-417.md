---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/
source: sources/en-documentation-openshift_container_platform-417.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:34

## Overview
This is the top-level documentation index for **OpenShift Container Platform (OCP) 4.17**. It serves as a table of contents organizing all official documentation into major categories: About, Install, Upgrade, Configure, Networking, Migrate, Manage, Reference, Virtualization, Develop, CI/CD, Observability, Integration, and API Reference.

## Key Concepts
- **OCP 4.17** is a specific release in the OpenShift Container Platform 4.x line, with documentation versions available from 3.0 through 4.21.
- Documentation is organized into **lifecycle phases**: Install → Upgrade → Configure → Manage, reflecting Day 0 through Day 2 operations.
- **Supported installation platforms**: AWS, Azure, Azure Stack Hub, Google Cloud, IBM Cloud, IBM Cloud (Classic), IBM Z/LinuxONE, IBM Power, IBM Power Virtual Server, Alibaba Cloud, Nutanix, OpenStack, OCI (Oracle), VMware vSphere, bare metal (UPI and IPI), single node, and "any platform."
- **On-premise installers**: Assisted Installer and Agent-based Installer are distinct installation methods for on-premise deployments.
- **OLM v1** (Operator Lifecycle Manager v1) is listed under Extensions as a **Technology Preview** feature.
- **Hosted control planes** is a distinct management paradigm listed under Manage.
- **OpenShift Virtualization** is a first-class capability with its own section.
- **Observability stack** includes: Monitoring, Power Monitoring, Network Observability, Logging, Cluster Observability Operator, OpenTelemetry, and Distributed Tracing.
- **CI/CD options**: Builds via BuildConfig, Builds via Shipwright, Pipelines (Tekton-based), GitOps (Argo CD-based), and Jenkins.
- **Networking plugins**: OVN-Kubernetes is the highlighted network plugin; Kubernetes NMState for node network management.
- **Migration paths**: Version 3→4 migration and Migration Toolkit for Containers (MTC).
- **Integration capabilities**: Service Mesh, Windows Container Support, and Lightspeed (AI assistant).

## Commands and Syntax
No specific commands on this index page. Key CLI documentation is referenced under **Reference → CLI tools**.

## Relationships
- **Installation** feeds into **Postinstallation configuration** (Day 2 ops) under Configure.
- **Machine management** and **Machine configuration** (under Manage) relate to **Nodes** and **Scalability and performance** (under Configure).
- **Networking** is a major standalone category with 10 sub-topics, connecting to **Network security**, **Ingress/load balancing**, and **Network Observability**.
- **Operators** (under Develop) connect to **Extensions/OLM v1**, **OperatorHub APIs**, and **Operator APIs**.
- **Storage** (under Configure) connects to **Storage APIs** (under API Reference).
- **Observability** encompasses monitoring, logging, tracing, and network observability — all interconnected.
- **Backup and restore** (under Manage) is critical for **Upgrade** workflows.
- **Disconnected environments** (under About) affects installation, upgrade, and operator management workflows.

## Exam-Relevant Points
- Know the **supported cloud and on-premise platforms** for OCP installation (AWS, Azure, GCP, vSphere, bare metal, etc.).
- Understand the distinction between **UPI (User-Provisioned Infrastructure)** and **IPI (Installer-Provisioned Infrastructure)** — bare metal has both options.
- **Assisted Installer** vs **Agent-based Installer** are two distinct on-premise installation methods.
- **Single Node OpenShift (SNO)** is a supported topology with its own documentation.
- **OVN-Kubernetes** is the primary network plugin (replacing OpenShift SDN in newer versions).
- **Day 2 operations** = Postinstallation configuration.
- **Shipwright** is the newer build framework; **BuildConfig** is the traditional OpenShift build mechanism.
- **Pipelines** = Tekton-based; **GitOps** = Argo CD-based.
- **OLM v1 is Technology Preview** in 4.17 — not GA.
- **Hosted control planes** is a management feature for running control planes separately.
- The **Cluster Observability Operator** and **Red Hat build of OpenTelemetry** are part of the observability stack.
- **Kubernetes NMState** is used for node-level network configuration.
- **Migration Toolkit for Containers (MTC)** is the tool for migrating workloads between clusters.

