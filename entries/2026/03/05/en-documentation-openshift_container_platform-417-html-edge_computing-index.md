---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/index
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:02

## Overview
This is the landing page for the Edge Computing section of OpenShift Container Platform 4.17 documentation. It covers configuring and deploying OpenShift clusters at the network edge using GitOps Zero Touch Provisioning (ZTP) to provision and manage far-edge sites.

## Key Concepts
- **Edge computing** in OpenShift refers to deploying clusters at the far edge of the network (e.g., cell towers, retail locations, remote facilities)
- **GitOps ZTP (Zero Touch Provisioning)** is the primary mechanism for provisioning and managing edge sites
- Edge deployments are designed to be managed at scale — many sites provisioned and configured declaratively via GitOps workflows
- This is a top-level documentation section in OCP 4.17, indicating edge computing is a first-class concern in the platform

## Commands and Syntax
No specific commands on this index page. The section links to sub-topics covering:
- GitOps ZTP configuration and deployment procedures
- Far-edge site management workflows

## Relationships
- **GitOps / ArgoCD**: ZTP relies on GitOps principles and typically uses ArgoCD for declarative cluster management
- **Infrastructure provisioning**: Connects to bare-metal provisioning, Assisted Installer, and agent-based installation methods commonly used at the edge
- **Cluster lifecycle management**: Edge clusters still require updates, monitoring, and policy enforcement — ties to RHACM (Red Hat Advanced Cluster Management)
- **Networking**: Edge deployments involve specialized networking considerations (limited bandwidth, intermittent connectivity)
- **Single-Node OpenShift (SNO)**: A common topology for edge sites where a full cluster is impractical

## Exam-Relevant Points
- GitOps ZTP is OpenShift's designated approach for deploying and managing far-edge sites at scale
- Edge computing is a distinct deployment model in OCP, with its own documentation section and tooling
- "Far edge" specifically refers to the outermost network locations (distinguished from "near edge" or data center edge)
- ZTP enables zero-touch, automated provisioning — minimizing the need for on-site technical personnel

