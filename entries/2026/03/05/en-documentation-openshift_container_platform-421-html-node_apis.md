---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/node_apis
source: sources/en-documentation-openshift_container_platform-421-html-node_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:51

## Overview
This is the landing page for the Node APIs reference guide in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of node-related API objects. The page itself contains minimal content beyond describing its purpose as a reference for node API objects.

## Key Concepts
- **Node APIs** are a category of API objects in OpenShift Container Platform that deal with node-level resources and configuration.
- Node APIs are part of the broader OpenShift API surface, organized separately from other API groups (e.g., Operator APIs, Security APIs).
- The reference covers API object specifications — the fields, types, and structure of each node-related resource.

## Commands and Syntax
No commands or configuration syntax are provided on this index page. The detailed API object specs (fields, types, required/optional parameters) would be found in the sub-pages.

## Relationships
- **Kubernetes Node objects**: OpenShift node APIs extend or wrap upstream Kubernetes node-related resources.
- **Machine API**: Nodes are provisioned and managed via the Machine API; node API objects represent the running state after provisioning.
- **Scheduling and workload placement**: Node APIs define labels, taints, conditions, and capacity that the scheduler uses for pod placement.
- **Cluster infrastructure**: Nodes are the compute layer that runs pods, so node APIs connect to virtually every workload-facing API.

## Exam-Relevant Points
- Know that OpenShift organizes its APIs into distinct groups; **Node APIs** is one such group.
- Node API objects describe the specifications and status of cluster nodes — understanding their structure is important for troubleshooting node issues.
- OpenShift 4.x versions maintain versioned API references; always consult the correct version's documentation.

