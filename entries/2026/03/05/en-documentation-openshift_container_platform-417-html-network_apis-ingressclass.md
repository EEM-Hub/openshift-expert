---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/ingressclass-networking-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-ingressclass.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:29

## Overview
IngressClass is a Kubernetes networking API resource (`networking.k8s.io/v1`) that represents the class of an Ingress object. It allows clusters to support multiple ingress controllers by associating Ingress resources with specific controller implementations. A single IngressClass can be marked as the default using an annotation, causing new Ingress resources without an explicit class to be automatically assigned to it.

## Key Concepts
- **IngressClass** is a cluster-scoped resource (not namespaced) of type `object`
- The annotation `ingressclass.kubernetes.io/is-default-class: "true"` marks an IngressClass as the default
- Only **one** IngressClass should have the default annotation set to true at a time
- `spec.controller` is a domain-prefixed path (max 250 chars, e.g. `"acme.io/ingress-controller"`) identifying which controller handles this class — this field is **immutable**
- `spec.parameters` references an API object for controller-specific configuration, and can be either cluster-scoped or namespace-scoped (controlled by the `scope` field, defaulting to `"Cluster"`)
- Parameters require `kind` and `name`; `namespace` is required when scope is `"Namespace"` and must be unset when scope is `"Cluster"`

## Commands and Syntax
**API Endpoints:**
```
# Collection operations
GET    /apis/networking.k8s.io/v1/ingressclasses          # list/watch
POST   /apis/networking.k8s.io/v1/ingressclasses          # create
DELETE /apis/networking.k8s.io/v1/ingressclasses          # delete collection

# Individual resource operations
GET    /apis/networking.k8s.io/v1/ingressclasses/{name}   # read
PUT    /apis/networking.k8s.io/v1/ingressclasses/{name}   # replace
PATCH  /apis/networking.k8s.io/v1/ingressclasses/{name}   # partial update
DELETE /apis/networking.k8s.io/v1/ingressclasses/{name}   # delete
```

**Query parameters of note:**
- `dryRun=All` — validates without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields (`Ignore`, `Warn` [default v1.23+], `Strict`)

**Watch endpoints** (`/watch/ingressclasses`) are deprecated; use the `watch` parameter on list operations instead.

## Relationships
- **Ingress** resources reference an IngressClass via their spec to select which controller handles them
- **Ingress Controllers** (e.g., HAProxy, NGINX, OpenShift Router) are identified by the `spec.controller` field
- **IngressClassParametersReference** connects to arbitrary API objects (cluster or namespace-scoped) for controller-specific configuration
- In OpenShift, the default IngressClass typically corresponds to the OpenShift Router (HAProxy-based)

## Exam-Relevant Points
- The default IngressClass annotation is `ingressclass.kubernetes.io/is-default-class: "true"` — new Ingress resources without an explicit class get this default
- `spec.controller` is **immutable** once set — you cannot change which controller handles a class after creation
- IngressClass is cluster-scoped, not namespace-scoped
- The `spec.parameters.scope` field defaults to `"Cluster"` — set to `"Namespace"` when referencing namespace-scoped configuration
- API group is `networking.k8s.io/v1`
- The `fieldValidation` parameter defaults to `Warn` in Kubernetes v1.23+

