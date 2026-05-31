---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/node_apis
source: sources/en-documentation-openshift_container_platform-417-html-node_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:53

## Overview
This is the landing page for the Node APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of node-related API objects. The page itself contains minimal technical content, acting primarily as a navigation entry point.

## Key Concepts
- **Node APIs** are a category of API objects in OpenShift Container Platform that deal with node-level resources and configuration.
- Node API objects govern how compute nodes behave, are configured, and interact with the cluster control plane.
- This reference covers OCP 4.17 specifically, though Node APIs exist across all supported versions (3.x through 4.x).

## Commands and Syntax
No commands or configuration syntax are provided on this index page. The detailed API specifications are linked from sub-pages.

## Relationships
- **Cluster infrastructure**: Node APIs connect to how the cluster manages worker and control plane nodes.
- **Machine API**: Node objects are often created/managed via Machine and MachineSet resources.
- **Scheduling**: Node APIs relate to scheduling, taints, tolerations, and node selectors.
- **Kubelet configuration**: Node-level tuning and kubelet parameters are governed by node API objects (e.g., `KubeletConfig`, `Node`, `RuntimeClass`).

## Exam-Relevant Points
- Know that OpenShift has a distinct **Node APIs** category separate from other API groups (e.g., Operator APIs, Security APIs).
- Node API objects define node-level behavior including runtime classes, resource profiles, and node configuration.
- Understanding the node API object model is foundational for cluster administration and troubleshooting node issues.

