---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/edge_computing
source: sources/en-documentation-openshift_container_platform-421-html-edge_computing.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:39

## Overview
This is the landing page for the Edge Computing section of OpenShift Container Platform 4.21 documentation. It covers how to configure and deploy OpenShift Container Platform clusters at the network edge — environments with constrained resources, limited connectivity, or proximity requirements to end users and data sources.

## Key Concepts
- **Edge computing** in OpenShift refers to deploying and managing clusters at the network edge, outside traditional data centers
- Edge deployments have unique constraints: limited bandwidth, intermittent connectivity, resource-constrained hardware, and remote management needs
- OpenShift provides specific tooling and topologies for edge scenarios

## Commands and Syntax
No commands or configuration syntax are present on this index page. The actual procedures are in the child pages covering specific edge deployment methods.

## Relationships
- **Cluster installation**: Edge clusters use specialized installation methods (e.g., single-node OpenShift, compact clusters)
- **Remote worker nodes**: Edge topologies often involve remote worker nodes connected back to a central control plane
- **GitOps / ZTP (Zero Touch Provisioning)**: Common patterns for managing fleets of edge clusters at scale
- **Single-Node OpenShift (SNO)**: A key topology for edge — runs control plane and workloads on a single node
- **RHACM (Red Hat Advanced Cluster Management)**: Often used as the hub for managing many edge clusters

## Exam-Relevant Points
- Edge computing is a first-class deployment model in OpenShift, with dedicated documentation and tooling
- Understand that edge deployments differ from standard deployments in topology, resource constraints, and management approach
- Know the relationship between edge computing and single-node OpenShift (SNO) deployments
- This section falls under OCP 4.21 — be aware of version-specific edge features

