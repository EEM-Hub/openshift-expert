---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/about/learn_more_about_openshift
source: sources/en-documentation-openshift_container_platform-417-html-about-learn_more_about_op.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:15

## Overview
This page serves as a learning roadmap for OpenShift Container Platform 4.17, organizing documentation resources by persona and task area. It maps out what cluster administrators, developers, SREs, and other roles need to learn, covering architecture, installation, cluster management, observability, storage, application development, and hosted control planes.

## Key Concepts
- **Persona-based organization**: Documentation is structured around roles — Cluster Administrator, Developer, App SRE — each with distinct learning paths
- **Architecture foundations**: Enterprise Kubernetes, OVN-Kubernetes networking, security/compliance, and backup/restore form the architectural base
- **Installation modes**: Standard installation, restricted/disconnected network installation, and installation into existing networks (existing VPC/VNet) are distinct paths
- **Cluster capabilities**: OpenShift 4.17 supports optional cluster capabilities that can be selectively enabled
- **Machine management**: Compute and control plane machines are managed via machine sets, with support for machine health checks and autoscaling
- **Hosted control planes (HCP)**: A deployment model where control planes run as hosted workloads, deployable on OpenShift Virtualization, AWS, bare metal, IBM Z, and IBM Power
- **Observability stack**: Includes distributed tracing (Red Hat build of OpenTelemetry), Network Observability, monitoring, and power monitoring (Tech Preview)
- **Developer tooling**: Includes odo (developer CLI), OpenShift Pipelines (CI/CD), Dev Spaces, Topology view, and application export capabilities

## Commands and Syntax
No specific commands on this page — it is a navigation/index page. Key referenced tools and interfaces:
- **odo** — developer-focused CLI for application development
- **OpenShift Pipelines** — CI/CD pipeline creation
- **OpenShift Update Service** — cluster updates in disconnected environments
- **Machine API** — programmatic machine management
- **CRDs** — extending cluster with custom resource definitions

## Relationships
- **Installation → Restricted Networks**: Disconnected installs require image mirroring; supported on AWS, GCP, vSphere, IBM Cloud, IBM Z/LinuxONE, IBM Power, bare metal
- **Cluster Admin → Operators**: Operators are central to managing cluster components and extending functionality
- **Networking → CNO**: Cluster Network Operator manages networking; supports multiple network interfaces and network policy
- **Observability → Monitoring**: Remote health monitoring, distributed tracing, and network observability are complementary monitoring capabilities
- **Hosted Control Planes → Virtualization/Cloud**: HCP can run on OpenShift Virtualization, AWS, bare metal, IBM Z, IBM Power — and in disconnected environments
- **Developer → Builds/Images**: Application development ties into build strategies, image management, and deployment mechanisms
- **Storage → CSI/ODF**: Storage management connects to Red Hat OpenShift Data Foundation

## Exam-Relevant Points
- OpenShift 4.17 has **optional cluster capabilities** that can be selectively enabled/disabled
- **Disconnected/restricted network** installations require mirroring installation images
- Installation into **existing VPC** (AWS, GCP) or **existing VNet** (Azure) is a supported pattern
- Machine management uses **machine sets** for both compute and control plane nodes
- **Machine health checks** and **cluster autoscaling** are distinct but related features
- Cluster updates can be performed via **web console**, **CLI**, or **OpenShift Update Service** (disconnected)
- **Hosted control planes** are a distinct deployment model with specific platform support and sizing requirements
- **RHCOS image layering** is available as an advanced installation capability
- **FIPS mode** is an installation-time option
- **Resource quotas** and **pruning** are key cluster management tasks
- **Network Observability** and **Power Monitoring** (Tech Preview) are part of the observability stack

