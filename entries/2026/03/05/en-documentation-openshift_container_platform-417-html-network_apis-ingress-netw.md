---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/ingress-networking-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-ingress-netw.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:29

## Overview
This page documents the Kubernetes Ingress resource (`networking.k8s.io/v1`) as used in OpenShift Container Platform 4.17. An Ingress is a collection of rules that allow inbound connections to reach cluster services by providing externally-reachable URLs, load balancing, SSL termination, and name-based virtual hosting. The page covers the full API specification, object structure, and REST API endpoints.

## Key Concepts
- **Ingress** is a standard Kubernetes resource (not OpenShift-specific) at API group `networking.k8s.io/v1`
- An Ingress defines **rules** that map hostnames and URL paths to backend services
- **defaultBackend** handles traffic that doesn't match any rule; if no rules and no defaultBackend, behavior is undefined
- **ingressClassName** links an Ingress to an IngressClass, which determines which ingress controller serves it — replaces the deprecated `kubernetes.io/ingress.class` annotation
- **Backend** can reference either a Kubernetes **Service** (by name + port) or a generic **resource** (TypedLocalObjectReference), but not both — they are mutually exclusive
- **Service port** can be specified by **name** or **number** (mutually exclusive)
- The referenced service must exist in the **same namespace** as the Ingress object
- **Host matching**: supports "precise" hosts (`foo.bar.com`) and "wildcard" hosts (`*.foo.com`) — wildcard matches only a single DNS label
- **pathType** is required on each path and has three values:
  - `Exact` — case-sensitive exact match
  - `Prefix` — element-wise prefix match split by `/` (e.g., `/foo/bar` matches `/foo/bar/baz` but NOT `/foo/barbaz`)
  - `ImplementationSpecific` — interpretation is up to the IngressClass
- When multiple paths match, the **longest matching path** wins
- **TLS**: only port 443 is supported; multiple hosts on the same TLS section are multiplexed via SNI; `secretName` references the TLS secret; if omitted, TLS routing is based on SNI hostname alone
- **Status** reports load balancer ingress points (IP or hostname) and exposed ports

## Commands and Syntax
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
spec:
  ingressClassName: openshift-default
  defaultBackend:
    service:
      name: default-svc
      port:
        number: 80
  tls:
  - hosts:
    - app.example.com
    secretName: app-tls-secret
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              name: http
```

**Key API endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/networking.k8s.io/v1/ingresses` | GET (list all) |
| `/apis/networking.k8s.io/v1/namespaces/{ns}/ingresses` | GET, POST, DELETE |
| `/apis/networking.k8s.io/v1/namespaces/{ns}/ingresses/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/networking.k8s.io/v1/namespaces/{ns}/ingresses/{name}/status` | GET, PUT, PATCH |

## Relationships
- **IngressClass** — determines which ingress controller handles this Ingress (via `ingressClassName`)
- **Service** — backends reference Services in the same namespace
- **Secret** — TLS configuration references a Secret containing the certificate/key
- **Route** — OpenShift's native Route resource provides similar functionality with additional features (edge/re-encrypt/passthrough TLS, more granular controls); Ingress objects are often converted to Routes by the OpenShift ingress controller
- **Ingress Controller / Router** — the component that watches Ingress resources and configures the actual load balancer

## Exam-Relevant Points
- Ingress API group is `networking.k8s.io/v1` — not `extensions/v1beta1` (deprecated)
- `pathType` is **required** on every path entry — know the three values (Exact, Prefix, ImplementationSpecific)
- Prefix matching is **element-wise by `/`** — `/foo/bar` does NOT match `/foo/barbaz`
- Longest matching path takes priority when multiple paths match
- TLS on Ingress only supports port **443**
- `ingressClassName` is the preferred way to select a controller (annotation `kubernetes.io/ingress.class` is deprecated but still honored)
- Backend `service` and `resource` are **mutually exclusive**; port `name` and `number` are also **mutually exclusive**
- Wildcard hosts (`*.foo.com`) match exactly one DNS label — `*` alone is not valid
- The service referenced by a backend must be in the **same namespace** as the Ingress
- In OpenShift, the ingress controller typically translates Ingress objects into Route objects

