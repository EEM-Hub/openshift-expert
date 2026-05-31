---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cluster_apis/cluster-apis
source: sources/en-documentation-openshift_container_platform-417-html-cluster_apis-cluster-apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:43

## Overview
This page covers the Cluster APIs in OpenShift Container Platform 4.17, specifically the IPAddress and IPAddressClaim custom resources from the Cluster API IPAM (IP Address Management) provider. These are part of the `ipam.cluster.x-k8s.io/v1beta1` API group, which integrates Kubernetes Cluster API IP address management into OpenShift.

## Key Concepts
- **IPAddress** (`ipam.cluster.x-k8s.io/v1beta1`) — A Kubernetes custom resource representing an allocated IP address. Type is `object`.
- **IPAddressClaim** (`ipam.cluster.x-k8s.io/v1beta1`) — A Kubernetes custom resource representing a request/claim for an IP address. Type is `object`.
- Both resources belong to the **Cluster API IPAM** subsystem (`ipam.cluster.x-k8s.io`), which is the upstream Kubernetes SIG Cluster Lifecycle project for IP address management.
- The API version is **v1beta1**, indicating it is a pre-GA but relatively stable API.
- These are part of OpenShift's integration with the **Cluster API (CAPI)** framework for declarative cluster lifecycle management.

## Commands and Syntax
```bash
# List IPAddress resources
oc get ipaddresses.ipam.cluster.x-k8s.io

# List IPAddressClaim resources
oc get ipaddressclaims.ipam.cluster.x-k8s.io

# Describe a specific IPAddress
oc describe ipaddress <name> -n <namespace>
```

## Relationships
- **Cluster API (CAPI)**: IPAddress and IPAddressClaim are part of the broader Cluster API ecosystem that OpenShift integrates for machine/infrastructure management.
- **Machine API**: Related to but distinct from the OpenShift-native Machine API; CAPI is the upstream Kubernetes equivalent.
- **IPAM Providers**: IPAddressClaim resources are fulfilled by IPAM providers (e.g., in-cluster IPAM or external providers) which create corresponding IPAddress objects.
- **Infrastructure Providers**: These resources support infrastructure provisioning workflows where static IP assignment is needed (e.g., vSphere, bare metal).

## Exam-Relevant Points
- The API group for Cluster API IPAM resources is `ipam.cluster.x-k8s.io/v1beta1`.
- IPAddressClaim is the **request** object; IPAddress is the **fulfilled allocation** object (claim/binding pattern similar to PVC/PV).
- These are `object` type custom resources managed at the cluster level.
- This feature reflects OpenShift's adoption of upstream Cluster API components alongside its own Machine API.

