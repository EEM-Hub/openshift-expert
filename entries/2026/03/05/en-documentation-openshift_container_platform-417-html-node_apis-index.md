---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-node_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:51

## Overview
This is the landing page for the Node APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the API objects related to node management and their detailed specifications. The page itself contains no substantive technical content beyond identifying the scope of the reference.

## Key Concepts
- **Node APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., Operator APIs, Security APIs)
- These APIs govern how nodes (the compute machines in a cluster) are defined, configured, and managed at the Kubernetes/OpenShift API level
- The reference covers OCP 4.17 specifically, though Node APIs exist across versions (4.2 through 4.21 listed)

## Commands and Syntax
No commands or configuration syntax are provided on this index page. The detailed API object specifications are linked from here.

## Relationships
- **Nodes** are the underlying compute resources that run pods and workloads — Node APIs connect to scheduling, machine management, and cluster infrastructure
- Related API groups likely include **Machine APIs** (provisioning nodes), **Operator APIs** (managing node-related operators like the Machine Config Operator), and **Config APIs** (cluster-wide node configuration)
- Node API objects interact with **kubelet configuration**, **machine config pools**, and **node selectors/affinity rules**

## Exam-Relevant Points
- Know that OpenShift organizes its APIs into distinct categories, with **Node APIs** being one such category
- Node API objects are part of the declarative configuration model — understanding their spec fields is important for node management tasks
- The API reference is version-specific; API objects and fields can change between OCP versions

