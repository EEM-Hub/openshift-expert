---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/service-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-service-v1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:33

## Overview
The Service [v1] API in OpenShift Container Platform 4.17 defines a named abstraction for network services. A Service provides a stable virtual IP and DNS name that proxies traffic to a set of pods selected by label selectors. It is a core Kubernetes resource (`apiVersion: v1`) that supports multiple exposure types (ClusterIP, NodePort, LoadBalancer, ExternalName) and dual-stack networking.

## Key Concepts

- **Service** is a named abstraction consisting of a local port the proxy listens on and a selector that determines which pods receive traffic
- **Service Types** (hierarchical — each builds on the previous):
  - **ClusterIP** (default): cluster-internal IP only
  - **NodePort**: allocates a port on every node, builds on ClusterIP
  - **LoadBalancer**: creates an external load balancer, builds on NodePort
  - **ExternalName**: aliases the service to a DNS CNAME; no proxying involved
- **Headless Service**: setting `clusterIP: "None"` — no virtual IP allocated, endpoints published directly; useful for StatefulSet peer discovery
- **Selectors**: route traffic to pods with matching label key/values; if empty/absent, Kubernetes assumes an external process manages endpoints
- **Dual-stack support**: `clusterIPs` holds max two entries; governed by `ipFamilyPolicy` (SingleStack, PreferDualStack, RequireDualStack) and `ipFamilies` (IPv4, IPv6)
- **Session affinity**: `sessionAffinity` supports `ClientIP` or `None`; ClientIP sticky timeout defaults to 10800s (3 hours), max 86400s (1 day)
- **externalTrafficPolicy**:
  - `Cluster` (default): routes to all endpoints evenly
  - `Local`: delivers only to node-local endpoints, preserves client source IP (drops traffic if no local endpoints)
- **internalTrafficPolicy**: same `Cluster`/`Local` semantics but for ClusterIP traffic
- **healthCheckNodePort**: auto-allocated or manually specified; only for LoadBalancer + externalTrafficPolicy=Local; lets external LBs probe endpoint availability
- **publishNotReadyAddresses**: treats all endpoints as ready; primary use case is StatefulSet headless services for SRV DNS peer discovery
- **trafficDistribution**: alpha field; `PreferClose` hints implementations to prefer topologically close (same-zone) endpoints
- **loadBalancerClass**: label-style identifier specifying which LB implementation handles the service; immutable once set
- **loadBalancerIP**: deprecated — non-portable, use implementation-specific annotations instead
- **allocateLoadBalancerNodePorts**: can be set to `false` if the LB doesn't rely on NodePorts

## Commands and Syntax

**API Endpoints:**
```
# List all services (cluster-wide)
GET /api/v1/services

# Namespaced operations
GET    /api/v1/namespaces/{namespace}/services          # list
POST   /api/v1/namespaces/{namespace}/services          # create
DELETE /api/v1/namespaces/{namespace}/services          # delete collection

# Single service operations
GET    /api/v1/namespaces/{namespace}/services/{name}   # read
PUT    /api/v1/namespaces/{namespace}/services/{name}   # replace
PATCH  /api/v1/namespaces/{namespace}/services/{name}   # partial update
DELETE /api/v1/namespaces/{namespace}/services/{name}   # delete

# Status subresource
GET    /api/v1/namespaces/{namespace}/services/{name}/status
PUT    /api/v1/namespaces/{namespace}/services/{name}/status
PATCH  /api/v1/namespaces/{namespace}/services/{name}/status
```

**ServicePort spec (required field: `port`):**
```yaml
ports:
  - name: http            # DNS_LABEL, must be unique within the service
    port: 80              # exposed service port
    targetPort: 8080      # pod port (number or named port)
    protocol: TCP         # TCP (default), UDP, or SCTP
    nodePort: 30080       # auto-assigned for NodePort/LoadBalancer if not specified
    appProtocol: http     # hint for richer protocol handling
```

**Key query parameters for create/update:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)

## Relationships

- **Pods / Endpoints / EndpointSlices**: Services select pods via label selectors; the system generates Endpoints and EndpointSlice resources accordingly
- **Routes / Ingress**: In OpenShift, Routes expose Services externally with TLS and hostname-based routing (higher-level than Service type LoadBalancer)
- **StatefulSets**: Use headless services (`clusterIP: None` + `publishNotReadyAddresses: true`) for stable DNS and peer discovery
- **NetworkPolicy**: Can reference Services indirectly through pod selectors
- **Cloud provider integration**: LoadBalancer type interacts with cloud LB controllers; `loadBalancerClass` selects specific implementations
- **DNS**: Services get DNS records (`<svc>.<ns>.svc.cluster.local`); ExternalName creates CNAME records

## Exam-Relevant Points

- **Four service types and their hierarchy**: ClusterIP → NodePort → LoadBalancer; ExternalName is separate (CNAME only, no proxying)
- **Default type is ClusterIP**; default sessionAffinity is `None`; default traffic policies are `Cluster`
- **Headless service** = `clusterIP: "None"` — know when and why to use it (StatefulSets, direct pod DNS)
- **externalTrafficPolicy: Local** preserves source IP but drops traffic on nodes with no local endpoints
- **targetPort** can be a number or a named port from the pod spec; if omitted, defaults to the `port` value
- **Dual-stack**: `ipFamilyPolicy` controls behavior — `RequireDualStack` fails on single-stack clusters
- **publishNotReadyAddresses** is critical for StatefulSet peer discovery via SRV records
- **`port` is the only required field** in a ServicePort definition
- **loadBalancerIP is deprecated** — use annotations instead
- **healthCheckNodePort** only applies when type=LoadBalancer AND externalTrafficPolicy=Local
- Services are namespaced resources at API version `v1`

