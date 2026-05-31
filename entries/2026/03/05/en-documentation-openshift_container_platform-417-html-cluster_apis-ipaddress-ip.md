---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cluster_apis/ipaddress-ipam-cluster-x-k8s-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-cluster_apis-ipaddress-ip.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:43



## Overview
The IPAddress resource (`ipam.cluster.x-k8s.io/v1beta1`) is a Cluster API IPAM (IP Address Management) object in OpenShift Container Platform 4.17. It represents an allocated IP address within the cluster's IP address management system, linking an address to the claim that requested it and the pool it was allocated from.

## Key Concepts
- **IPAddress** is a namespaced custom resource under the `ipam.cluster.x-k8s.io` API group (v1beta1)
- It is part of the **Cluster API IPAM** subsystem, not core Kubernetes networking
- The spec has four **required fields**: `address`, `claimRef`, `poolRef`, `prefix`
- **claimRef** links the IPAddress back to the IPAddressClaim that triggered its creation (references by `name`)
- **poolRef** references the IP pool from which the address was allocated; requires `kind` and `name` (and `apiGroup` for non-core resources)
- **gateway** is an optional field specifying the network gateway for the address's network
- **prefix** is an integer representing the CIDR prefix length (e.g., 24 for a /24 subnet)

## Commands and Syntax
**API Endpoints:**
- `GET /apis/ipam.cluster.x-k8s.io/v1beta1/ipaddresses` — list all IPAddresses cluster-wide
- `GET /apis/ipam.cluster.x-k8s.io/v1beta1/namespaces/{namespace}/ipaddresses` — list in namespace
- `POST /apis/ipam.cluster.x-k8s.io/v1beta1/namespaces/{namespace}/ipaddresses` — create
- `GET/PUT/PATCH/DELETE .../ipaddresses/{name}` — CRUD on a specific IPAddress

**fieldValidation options** (on POST/PUT/PATCH):
- `Ignore` — silently drop unknown fields (default pre-v1.23)
- `Warn` — warn on unknown/duplicate fields (default v1.23+)
- `Strict` — reject request if unknown or duplicate fields present

**Example spec structure:**
```yaml
apiVersion: ipam.cluster.x-k8s.io/v1beta1
kind: IPAddress
metadata:
  name: my-ip
  namespace: my-namespace
spec:
  address: "10.0.0.5"
  prefix: 24
  gateway: "10.0.0.1"
  claimRef:
    name: my-ip-claim
  poolRef:
    apiGroup: ipam.cluster.x-k8s.io
    kind: InClusterIPPool
    name: my-pool
```

## Relationships
- **IPAddressClaim** — the claim resource that triggers IPAddress allocation; referenced via `spec.claimRef`
- **IP Pool resources** (e.g., InClusterIPPool) — the pool from which addresses are drawn; referenced via `spec.poolRef`
- **Cluster API (CAPI)** — IPAddress is part of the Cluster API IPAM provider framework for managing IP assignments to cluster machines
- **Machine/Node networking** — ultimately these addresses get assigned to machines provisioned by Cluster API

## Exam-Relevant Points
- The API group is `ipam.cluster.x-k8s.io/v1beta1` — not part of core Kubernetes networking
- IPAddress is a **namespaced** resource (namespace-scoped CRUD operations)
- Required spec fields: `address`, `claimRef`, `poolRef`, `prefix` — gateway is optional
- `poolRef` requires both `kind` and `name`; `apiGroup` is required for non-core API group resources
- The `dryRun=All` parameter is available on mutating operations (POST, PUT, PATCH, DELETE)
- This resource exists as part of the Cluster API integration, relevant to cluster lifecycle management in OpenShift 4.17

