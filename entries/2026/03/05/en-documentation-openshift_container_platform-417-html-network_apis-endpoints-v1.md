---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/endpoints-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-endpoints-v1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:28

## Overview
The Endpoints `[v1]` resource is a core Kubernetes API object that represents the set of network endpoints (IP address + port combinations) backing a Service. Each Endpoints object contains subsets that group addresses sharing common ports, distinguishing between ready and not-ready addresses. This is the mechanism by which Services discover and route traffic to backend Pods.

## Key Concepts
- **Endpoints** are a collection of IP:port pairs that implement the actual service — they are the "backing targets" of a Kubernetes Service
- **Subsets** group addresses by shared IPs; the full endpoint set is the **union of all subsets**
- The expanded endpoints within a subset are the **Cartesian product of Addresses × Ports** (every address paired with every port)
- **Addresses** — IPs marked as **ready**; safe for load balancers and clients to use
- **NotReadyAddresses** — IPs not yet ready due to: still starting, failed readiness check, or failed liveness check
- An address **never appears in both Addresses and NotReadyAddresses** within the same subset
- A single address with mixed ready/not-ready ports across containers will appear in **different subsets** for different ports
- **EndpointAddress** requires `ip` (cannot be loopback `127.0.0.0/8`, link-local `169.254.0.0/16`, or link-local multicast `224.0.0.0/24`)
- **EndpointPort** requires `port`; protocol defaults to **TCP** (valid: TCP, UDP, SCTP)
- `appProtocol` supports hints like `kubernetes.io/h2c`, `kubernetes.io/ws`, `kubernetes.io/wss`
- `targetRef` links an endpoint address back to the originating object (typically a Pod)
- API group: core `v1` (path prefix `/api/v1/`)

## Commands and Syntax
```bash
# List all endpoints across namespaces
GET /api/v1/endpoints

# List endpoints in a namespace
GET /api/v1/namespaces/{namespace}/endpoints

# Create endpoints
POST /api/v1/namespaces/{namespace}/endpoints

# Read specific endpoints
GET /api/v1/namespaces/{namespace}/endpoints/{name}

# Update endpoints (full replace)
PUT /api/v1/namespaces/{namespace}/endpoints/{name}

# Partial update
PATCH /api/v1/namespaces/{namespace}/endpoints/{name}

# Delete specific endpoints
DELETE /api/v1/namespaces/{namespace}/endpoints/{name}

# Delete collection
DELETE /api/v1/namespaces/{namespace}/endpoints
```

Typical CLI equivalents:
```bash
oc get endpoints -n <namespace>
oc describe endpoints <name> -n <namespace>
```

Query parameters: `dryRun=All` for dry-run; `fieldValidation` accepts `Ignore`, `Warn` (default v1.23+), or `Strict`.

## Relationships
- **Service** — Endpoints are auto-managed by the Endpoints controller to match a Service's selector; the Endpoints object shares the Service's name
- **Pods** — `targetRef` in each EndpointAddress typically points to the backing Pod
- **EndpointSlice** — the newer, scalable replacement for Endpoints (handles large numbers of backends better); Endpoints is the legacy v1 API
- **kube-proxy / OVN-Kubernetes** — consumes Endpoints to program iptables/OVS rules for service routing
- **Readiness/Liveness Probes** — directly affect whether a Pod's IP lands in `addresses` vs `notReadyAddresses`
- **Nodes** — `nodeName` field enables topology-aware routing

## Exam-Relevant Points
- Endpoints are **namespaced** core `v1` objects
- The Endpoints object is **automatically created** with the same name as the Service when the Service has a selector
- **Manual Endpoints** (no selector on the Service) allow routing to external IPs or other namespaces — a common exam scenario for integrating external services
- The endpoint set is **Addresses × Ports** (Cartesian product) — understand how multiple addresses and ports combine
- IPs in `notReadyAddresses` have failed health checks or are still starting — they are **excluded from load balancing**
- Forbidden IP ranges for endpoint addresses: loopback, link-local, link-local multicast
- The `/watch` endpoints are **deprecated** in favor of the `watch` query parameter on list operations
- `fieldValidation=Strict` rejects unknown/duplicate fields (useful for catching manifest errors)

