---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:11

## Overview
This is the landing page for the Edge Computing section of OpenShift Container Platform 4.17 documentation. It covers configuring and deploying OpenShift clusters at the network edge using GitOps Zero Touch Provisioning (ZTP) to provision and manage far-edge sites.

## Key Concepts
- **Edge computing** in OpenShift refers to deploying clusters at the far edge of the network (e.g., cell towers, retail locations, industrial sites)
- **GitOps ZTP (Zero Touch Provisioning)** is the primary mechanism for provisioning and managing edge sites
- Edge deployments are designed for scale — managing many remote sites from a central hub
- This is a top-level documentation category in OCP 4.17, indicating edge computing is a first-class workload pattern

## Commands and Syntax
- No specific commands on this index page; commands are in sub-pages covering GitOps ZTP workflows

## Relationships
- **GitOps ZTP**: The provisioning and lifecycle management framework for edge sites
- **ACM (Advanced Cluster Management)**: Typically the hub-side component managing edge clusters
- **Single-Node OpenShift (SNO)**: Common deployment topology for edge sites with constrained resources
- **Cluster deployment**: Edge computing builds on core cluster installation and configuration concepts
- **Networking**: Edge sites often involve constrained or disconnected network environments

## Exam-Relevant Points
- GitOps ZTP is the Red Hat-recommended approach for deploying and managing edge clusters at scale
- Edge computing in OpenShift targets "far edge" use cases (not near-edge or regional data centers)
- Understanding the relationship between hub clusters and managed edge sites is fundamental to the edge computing model

