---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/ingress-config-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-ingress-confi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:52

## Overview
The Ingress resource (`config.openshift.io/v1`) is a cluster-wide singleton (canonical name: `cluster`) that defines ingress configuration for an OpenShift cluster. It controls the default domain for routes, optional apps domain overrides, load balancer platform settings, HSTS policy enforcement, and component route customization. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **Canonical name is `cluster`** — there is exactly one Ingress config resource per cluster
- **`spec.domain`** — sets the default domain for route host generation (`<route-name>.<route-namespace>.<domain>`) and the wildcard domain for the default IngressController (`*.<domain>`). **Cannot be changed after installation.**
- **`spec.appsDomain`** — optional alternative domain for Route host generation; unlike `domain`, it **can be modified post-install**. Requires a new IngressController with a wildcard certificate.
- **`spec.componentRoutes`** — allows cluster-admins to customize hostnames and serving certificates for OpenShift-managed component routes (e.g., console, OAuth). Entries must match `status.componentRoutes` by namespace/name.
- **`spec.componentRoutes[].servingCertKeyPairSecret`** — references a `kubernetes.io/tls` secret in the `openshift-config` namespace. Not needed if using the default routing suffix.
- **`spec.loadBalancer.platform`** — platform-specific LB config. Supported platform types: AWS, Azure, BareMetal, GCP, Libvirt, OpenStack, VSphere, oVirt, KubeVirt, EquinixMetal, PowerVS, AlibabaCloud, Nutanix, None.
- **AWS LB types**: `Classic` (default, L4/L7) or `NLB` (L4 only, Network Load Balancer).
- **`spec.requiredHSTSPolicies`** — enforces HSTS policies on routes via the annotation `haproxy.router.openshift.io/hsts_header`. Matching is by `domainPatterns` and optional `namespaceSelector`; first match wins. Routes not matching any policy can use any HSTS annotation.
- **HSTS maxAge** — configurable with `smallestMaxAge` and `largestMaxAge` bounds; setting `max-age=0` removes HSTS from a host.
- **`status.defaultPlacement`** — set at install time; determines whether ingress router pods run on **control-plane** or **worker** nodes (default: Workers).
- **`status.componentRoutes`** — operators write the current status of configurable routes here; conditions include Available, Degraded, and Progressing.

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET    /apis/config.openshift.io/v1/ingresses          # List
POST   /apis/config.openshift.io/v1/ingresses          # Create
DELETE /apis/config.openshift.io/v1/ingresses          # Delete collection

# Single resource operations
GET    /apis/config.openshift.io/v1/ingresses/{name}   # Read
PUT    /apis/config.openshift.io/v1/ingresses/{name}   # Replace
PATCH  /apis/config.openshift.io/v1/ingresses/{name}   # Partial update
DELETE /apis/config.openshift.io/v1/ingresses/{name}   # Delete

# Status subresource
GET    /apis/config.openshift.io/v1/ingresses/{name}/status
PUT    /apis/config.openshift.io/v1/ingresses/{name}/status
PATCH  /apis/config.openshift.io/v1/ingresses/{name}/status
```

**HSTS annotation example:**
```
haproxy.router.openshift.io/hsts_header: max-age=31536000;preload;includeSubDomains
```

**Domain pattern matching:**
```
*.foo.com   — matches everything under foo.com
foo.com     — matches only foo.com exactly
# To cover both, specify both patterns
```

## Relationships

- **IngressController** (`operator.openshift.io/v1`) — the Ingress config feeds defaults into IngressController behavior (domain, LB type, node placement)
- **Routes** — the `domain` and `appsDomain` fields control default hostname generation for Routes
- **Infrastructure** (`config.openshift.io/v1`) — the platform type in loadBalancer config aligns with the cluster's infrastructure provider
- **Secrets** (`openshift-config` namespace) — component route serving certificates reference TLS secrets here
- **Operators** — individual operators populate `status.componentRoutes` to advertise customizable routes

## Exam-Relevant Points

- The Ingress config resource canonical name is always `cluster` — there is only one per cluster
- `spec.domain` is **immutable** after installation; `spec.appsDomain` **can** be changed post-install
- Route hostname pattern: `<route-name>.<route-namespace>.<domain>`
- On AWS, LB type defaults to **Classic**; can be set to **NLB** for network load balancing
- HSTS policies are enforced via `requiredHSTSPolicies` and the `haproxy.router.openshift.io/hsts_header` annotation — first matching policy wins
- Changing HSTS policy config does **not** break already-admitted routes but may reject updates to them
- `status.defaultPlacement` controls whether ingress routers land on control-plane or worker nodes (default: **Workers**)
- Component route customization requires matching entries between `spec.componentRoutes` and `status.componentRoutes` by namespace and name
- Serving certificate secrets for component routes must be type `kubernetes.io/tls` in the `openshift-config` namespace
- The API group is `config.openshift.io/v1` (not `networking` or `operator`)

