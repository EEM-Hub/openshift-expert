---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/installing_a_two_node_openshift_cluster
source: sources/en-documentation-openshift_container_platform-421-html-installing_a_two_node_ope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:42

## Overview
This page covers the installation of a Two Node OpenShift cluster on OpenShift Container Platform 4.21. The page title references "Two Node OpenShift" but the abstract describes installing OpenShift Container Platform on a single node, suggesting this topology involves two nodes where one serves dual roles (control plane + worker). The actual content provided is minimal (just headers and navigation).

## Key Concepts
- **Two Node OpenShift (TNO)**: A minimal OpenShift cluster topology using only two nodes, distinct from both Single Node OpenShift (SNO) and the standard three-control-plane topology.
- Two Node OpenShift is available as of OCP 4.21, indicating it is a newer supported topology.
- The abstract's mention of "single node" installation suggests TNO may build on or relate to SNO concepts, with the second node providing high availability or worker capacity.

## Commands and Syntax
- No specific commands or configuration syntax were present in the extracted content.

## Relationships
- **Single Node OpenShift (SNO)**: TNO appears closely related to SNO — the abstract references single-node installation, suggesting TNO extends or builds upon SNO patterns.
- **Installation methods**: TNO is part of the broader OCP installation documentation and likely supports agent-based or assisted installer workflows.
- **High Availability**: Two-node clusters bridge the gap between SNO (no HA) and standard 3+ control-plane clusters (full HA), relevant for edge and resource-constrained environments.
- **Edge/Remote deployments**: TNO targets use cases where a full cluster is too heavy but a single node lacks redundancy.

## Exam-Relevant Points
- Two Node OpenShift is a supported topology starting in OCP 4.21.
- TNO is distinct from SNO (1 node) and standard HA clusters (3+ control plane nodes).
- Understanding the minimum node requirements for different OCP topologies: SNO (1), TNO (2), standard (3 control plane + workers).
- The page is listed under OCP 4.21 documentation, marking it as a newer feature — exam questions may test awareness of which versions support which topologies.

