---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/endpointslice-discovery-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-endpointslic.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:28



## Overview
EndpointSlice is a Kubernetes API resource (`discovery.k8s.io/v1`) that represents a subset of endpoints implementing a Service. Multiple EndpointSlice objects may exist for a single Service, selected by labels and joined together to produce the full set of endpoints. This is the successor to the older Endpoints resource, designed to scale better by splitting endpoint data into smaller, manageable slices.

## Key Concepts
- **EndpointSlice** represents a *subset* of backends for a Service; multiple slices are joined via labels to form the complete set
- **Required fields**: `addressType` and `endpoints`
- **addressType** is immutable after creation and supports three values: `IPv4`, `IPv6`, `FQDN`
- Each slice can hold a **maximum of 1000 endpoints** and **100 ports**
- Each endpoint requires at least one `address` (max 100 addresses per endpoint)
- **Endpoint conditions** track three states:
  - `ready` — prepared to receive traffic (nil = unknown, treat as ready)
  - `serving` — like ready but set regardless of terminating state
  - `terminating` — endpoint is shutting down
- `ready` should **never be true** for terminating endpoints unless `publishNotReadyAddresses` is set on the Service
- **Topology-aware routing** is supported via `endpoints[].hints.forZones`, indicating which zones should consume an endpoint
- `endpoints[].zone` and `endpoints[].nodeName` provide topology information (replacing the deprecated `deprecatedTopology` field)
- Port `protocol` supports `TCP` (default), `UDP`, and `SCTP`
- `appProtocol` supports IANA standard names plus Kubernetes-defined prefixes: `kubernetes.io/h2c`, `kubernetes.io/ws`, `kubernetes.io/wss`

## Commands and Syntax
```bash
# List all EndpointSlices cluster-wide
oc get endpointslices -A

# List EndpointSlices for a specific service
oc get endpointslices -n <namespace> -l kubernetes.io/service-name=<service-name>

# Get details of a specific EndpointSlice
oc get endpointslice <name> -n <namespace> -o yaml
```

**API endpoints:**
| Method | Path | Action |
|--------|------|--------|
| GET | `/apis/discovery.k8s.io/v1/endpointslices` | List all (cluster-wide) |
| GET | `/apis/discovery.k8s.io/v1/namespaces/{ns}/endpointslices` | List in namespace |
| POST | `/apis/discovery.k8s.io/v1/namespaces/{ns}/endpointslices` | Create |
| GET | `/apis/discovery.k8s.io/v1/namespaces/{ns}/endpointslices/{name}` | Read |
| PUT | `.../endpointslices/{name}` | Replace |
| PATCH | `.../endpointslices/{name}` | Partial update |
| DELETE | `.../endpointslices/{name}` | Delete |
| DELETE | `/apis/discovery.k8s.io/v1/namespaces/{ns}/endpointslices` | Delete collection |

## Relationships
- **Service** → EndpointSlice: Services are backed by one or more EndpointSlices; the EndpointSlice controller automatically creates/manages them
- **Replaces Endpoints**: EndpointSlice is the scalable successor to the `v1/Endpoints` resource
- **Pods/Nodes**: `targetRef` references the backing Pod; `nodeName` and `zone` link to cluster topology
- **Topology-aware routing**: `hints.forZones` integrates with OpenShift/Kubernetes topology-aware traffic routing (formerly "topology hints")
- **Network policies and kube-proxy**: kube-proxy (or OVN-Kubernetes in OpenShift) consumes EndpointSlices to program iptables/OVS rules

## Exam-Relevant Points
- EndpointSlice API group is `discovery.k8s.io/v1` (not `v1` core)
- `addressType` is **immutable** after creation
- Maximum **1000 endpoints per slice**, **100 ports per slice**
- Three address types: `IPv4`, `IPv6`, `FQDN`
- Three endpoint conditions: `ready`, `serving`, `terminating` — know the distinction between `ready` and `serving` (serving remains true during termination)
- Default port protocol is `TCP`
- `deprecatedTopology` is deprecated; use `zone` and `nodeName` instead
- A nil `ready` condition should be interpreted as ready by consumers
- Port with nil value means "all ports"
- Each port in a slice must have a **unique name**

