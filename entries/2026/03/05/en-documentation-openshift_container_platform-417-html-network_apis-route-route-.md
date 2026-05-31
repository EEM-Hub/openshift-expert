---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/route-route-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-route-route-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:33

## Overview

The Route resource (`route.openshift.io/v1`) is an OpenShift-specific API object that exposes Services through an HTTP(S)-aware load balancing and proxy layer via public DNS entries. Routes support TLS termination, traffic splitting across multiple backends with weighted distribution, HTTP header manipulation, and wildcard policies. The router (typically HAProxy-based) sits outside the cluster firewall and communicates directly with service endpoints.

## Key Concepts

- **Route** exposes a Service externally via a public DNS hostname — OpenShift's alternative to Kubernetes Ingress
- Once created, the `host` field **cannot be changed**; routers resolve conflicts by preferring the oldest route with a given host
- A route points to **one primary backend** (`spec.to`) and up to **3 alternate backends** (`spec.alternateBackends`) — all must be Services
- **Backend weights** range from 0–256 (default 100); weight 0 suppresses traffic; all-zero weights return 503
- Traffic distribution uses **round-robin** scheduling proportional to weight ratios
- **Wildcard policy** supports only `Subdomain` or `None`
- `spec.subdomain` allows requesting a DNS subdomain under the ingress controller's domain (e.g., `frontend` → `frontend.apps.mycluster.com`)
- **HTTP/2 ALPN** requires a custom (non-wildcard) certificate on the route; routes using the default certificate do not get HTTP/2
- **HTTP header actions** can Set or Delete request/response headers (max 20 each), using HAProxy format strings; not available with TLS passthrough
- Header action precedence: Route request actions execute **after** IngressController actions; Route response actions execute **before** IngressController actions
- Reserved headers that **cannot** be modified: `Strict-Transport-Security`, `Proxy`, `Cookie`, `Set-Cookie`
- Route status tracks which routers have admitted the route via `status.ingress[]` conditions
- Compatibility level 1: Stable within a major release for 12 months or 3 minor releases

## Commands and Syntax

**TLS termination types** (`spec.tls.termination`):
- `edge` — TLS terminated at router, HTTP to backend (default)
- `passthrough` — traffic sent directly to backend without TLS termination (incompatible with httpHeader actions)
- `reencrypt` — TLS terminated at router, HTTPS to backend

**Insecure edge termination policy** (`spec.tls.insecureEdgeTerminationPolicy`):
- `None` — no traffic on insecure port (default)
- `Allow` — traffic sent to server on insecure port (edge/reencrypt only)
- `Redirect` — clients redirected to secure port

**TLS certificate fields**:
- `certificate` — single serving certificate (not a chain, no CA)
- `key` — private key
- `caCertificate` — CA certificate
- `destinationCACertificate` — CA cert for final destination (reencrypt health checks)
- `externalCertificate` — reference to a Secret in the same namespace by name

**API endpoints**:
```
GET    /apis/route.openshift.io/v1/routes                                    # list all routes cluster-wide
POST   /apis/route.openshift.io/v1/namespaces/{namespace}/routes             # create a route
GET    /apis/route.openshift.io/v1/namespaces/{namespace}/routes/{name}       # read a route
PUT    /apis/route.openshift.io/v1/namespaces/{namespace}/routes/{name}       # replace a route
PATCH  /apis/route.openshift.io/v1/namespaces/{namespace}/routes/{name}       # patch a route
DELETE /apis/route.openshift.io/v1/namespaces/{namespace}/routes/{name}       # delete a route
GET    /apis/route.openshift.io/v1/namespaces/{namespace}/routes/{name}/status # read route status
```

## Relationships

- **Service**: Routes target Services exclusively (`spec.to.kind` must be `Service`); the router resolves Service endpoints directly
- **IngressController**: Controls the domain under which routes are exposed; header actions on routes interact with IngressController-level header actions (with defined precedence order)
- **TLS/Certificates**: Routes can reference external certificates via `externalCertificate` (a Secret in the same namespace) or embed certs inline
- **HAProxy**: The default OpenShift router implementation; header values use HAProxy format strings
- **Kubernetes Ingress**: Routes are the OpenShift-native equivalent, with richer TLS and traffic-splitting features

## Exam-Relevant Points

- Three TLS termination types: **edge** (default), **passthrough**, **reencrypt** — know the differences
- Passthrough routes are **incompatible** with HTTP header actions
- Backend weights: 0–256 range, default 100, weight 0 suppresses, all-zero returns 503
- Maximum **4 backends** total (1 primary + 3 alternate)
- Host field is **immutable** after creation; oldest route wins on conflict
- `insecureEdgeTerminationPolicy` defaults to `None`; `Redirect` is common for forcing HTTPS
- HTTP/2 ALPN requires a **custom certificate** (not the default wildcard)
- `destinationCACertificate` is used with **reencrypt** termination for backend health checks
- Route actions override IngressController actions for request headers of the same name
- Maximum **20 header actions** each for request and response

