---
source_url: https://docs.redhat.com/en/documentation/openshift_dedicated/4
source: sources/en-documentation-openshift_dedicated-4.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:03

## Overview
This is the top-level documentation index for **OpenShift Dedicated 4**, Red Hat's fully managed OpenShift service. It organizes all documentation into categories covering cluster lifecycle, administration, networking, CI/CD, and reference materials.

## Key Concepts
- **OpenShift Dedicated (OSD)** is a managed OpenShift offering — Red Hat handles the infrastructure and control plane
- Supported cloud providers: **AWS** and **Google Cloud** (dedicated install guides for each)
- Documentation is organized into major categories: Get Started, Upgrading, Manage Clusters, Networking, CI/CD, and Reference
- OSD supports the same core OpenShift capabilities: Operators, builds, registry, storage, nodes, serverless, monitoring, logging
- Cluster management is done via **OpenShift Cluster Manager** (OCM) — a dedicated web console for provisioning and configuring OSD clusters
- Security is addressed through **authentication/authorization**, **security context constraints**, and **network security/policies**

## Commands and Syntax
No direct commands on this index page. Key tooling referenced:
- **CLI tools** — documented under Reference (the `oc` CLI and related tools)
- **OpenShift Cluster Manager** — web-based cluster provisioning and management
- **Web console** — standard OpenShift web console for day-to-day operations

## Relationships
- **OSD vs OCP**: OSD is the managed variant of OpenShift Container Platform; many concepts (Operators, builds, networking, storage) are shared
- **Networking**: Uses **OVN-Kubernetes** as the network plugin; ingress/load balancing and network policies are separate subsections
- **CI/CD ecosystem**: Supports **Tekton Pipelines**, **Shipwright** builds, **BuildConfig** (legacy builds), **GitOps** (Argo CD), and **Jenkins**
- **Observability stack**: Split across Monitoring (Prometheus/Alertmanager), Logging, and a general Observability overview
- **Serverless**: OpenShift Serverless (Knative) is available as an add-on capability

## Exam-Relevant Points
- OSD runs on **AWS** and **Google Cloud** only — no Azure or on-prem
- Cluster provisioning and configuration is done through **OpenShift Cluster Manager** (not directly via `openshift-install`)
- OSD has a distinct **shared responsibility model** — Red Hat manages control plane and infrastructure; customers manage workloads
- **Security context constraints (SCCs)** are the mechanism for security/compliance configuration
- Two build strategies are highlighted: **Shipwright** (newer, extensible) and **BuildConfig** (traditional)
- **OVN-Kubernetes** is the network plugin for OSD (not OpenShift SDN)
- The **Planning your environment** section is critical for understanding prerequisites and sizing before cluster creation

