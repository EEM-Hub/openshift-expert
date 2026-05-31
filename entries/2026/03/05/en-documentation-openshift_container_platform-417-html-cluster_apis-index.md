---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cluster_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-cluster_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:43

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Cluster APIs reference guide. It serves as an index to detailed specifications of all cluster API objects (Custom Resources and core Kubernetes resources) available in an OCP 4.17 cluster. The page itself contains no substantive technical content beyond introducing the reference.

## Key Concepts
- **Cluster APIs** are the Kubernetes and OpenShift-specific API objects that define and manage cluster resources declaratively.
- OCP exposes both upstream Kubernetes APIs and custom OpenShift API objects (e.g., `Route`, `BuildConfig`, `DeploymentConfig`, `ClusterVersion`, `MachineSet`).
- This reference covers the full set of API objects available in OCP 4.17, including their spec and status fields.
- API objects are the foundation of the declarative model — every cluster resource (nodes, networking, storage, builds, image streams, operators) is represented as an API object.

## Commands and Syntax
No specific commands on this landing page. Related commands for exploring cluster APIs:
```bash
# List all API resources available in the cluster
oc api-resources

# Get detailed info about a specific API resource
oc explain <resource>
oc explain <resource>.spec

# View API versions
oc api-versions
```

## Relationships
- **Operators**: Many cluster APIs are managed by Operators (e.g., `ClusterVersion` by the Cluster Version Operator).
- **RBAC**: Access to cluster APIs is controlled via Roles and ClusterRoles.
- **Custom Resource Definitions (CRDs)**: OpenShift-specific APIs are implemented as CRDs on top of Kubernetes.
- **CLI (oc/kubectl)**: The primary interface for interacting with these APIs.
- **Admission controllers and webhooks**: Validate and mutate API object requests.

## Exam-Relevant Points
- Know that `oc api-resources` lists all available API objects and their short names, API groups, and whether they are namespaced.
- `oc explain` is the key command for inspecting API object schemas directly from the cluster.
- Understand the distinction between cluster-scoped APIs (e.g., `ClusterRole`, `Node`, `ClusterVersion`) and namespace-scoped APIs (e.g., `Pod`, `Deployment`, `Route`).
- OCP 4.17 extends the Kubernetes API with OpenShift-specific resources — familiarity with which resources are OpenShift-specific vs. upstream Kubernetes is important.

