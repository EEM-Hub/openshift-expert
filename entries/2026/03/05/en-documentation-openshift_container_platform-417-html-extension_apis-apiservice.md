---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extension_apis/apiservice-apiregistration-k8s-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-extension_apis-apiservice.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:11



## Overview
The APIService resource (`apiregistration.k8s.io/v1`) represents a server for a particular API GroupVersion in Kubernetes/OpenShift. It is the mechanism by which the API aggregation layer registers and discovers API servers, enabling extension of the Kubernetes API with custom API servers. The resource name must follow the format "version.group".

## Key Concepts
- **APIService** is a cluster-scoped object that registers an API group/version with the Kubernetes API aggregation layer
- Only **HTTPS** is supported for communication with the backing API server, though TLS certificate verification can be disabled (discouraged)
- **caBundle**: PEM-encoded CA bundle for validating the API server's certificate; if omitted, system trust roots are used
- **groupPriorityMinimum** (required): Controls group ordering — higher values mean higher priority (e.g., `*.k8s.io` at 18000, PaaS platforms like OpenShift recommended at 2000s)
- **versionPriority** (required): Controls version ordering within a group — higher values are preferred; must be > 0
- **Version sorting**: "Kube-like" versions (e.g., `v1`, `v2beta1`) sort before non-kube-like strings; GA > beta > alpha
- **service** reference: Points to the Kubernetes Service (name, namespace, port) that backs the API server; port defaults to 443
- **Status conditions**: Track the health/availability of the APIService with standard condition fields (type, status, reason, message, lastTransitionTime)

## Commands and Syntax
**API Endpoints:**
```
# List/create/delete collection
GET/POST/DELETE /apis/apiregistration.k8s.io/v1/apiservices

# Get/update/delete a specific APIService
GET/PUT/PATCH/DELETE /apis/apiregistration.k8s.io/v1/apiservices/{name}

# Read/update status subresource
GET/PUT/PATCH /apis/apiregistration.k8s.io/v1/apiservices/{name}/status
```

**Common query parameters:**
- `dryRun=All` — validate without persisting changes
- `fieldValidation` — controls handling of unknown/duplicate fields: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (reject on unknown fields)

**Watch endpoints** (deprecated — use `watch` parameter on list instead):
```
GET /apis/apiregistration.k8s.io/v1/watch/apiservices
GET /apis/apiregistration.k8s.io/v1/watch/apiservices/{name}
```

## Relationships
- **API Aggregation Layer**: APIService is the core resource for Kubernetes API aggregation, allowing custom API servers to extend the cluster API
- **Kubernetes Services**: The `.spec.service` field references a Service that routes traffic to the extension API server
- **Custom Resource Definitions (CRDs)**: An alternative to API aggregation for extending the API; CRDs are simpler but less flexible
- **OpenShift Extension APIs**: APIService is part of the OpenShift Extension APIs category, alongside other extension mechanisms
- **TLS/Certificate Management**: Relates to cluster CA bundles and certificate verification for secure API server communication

## Exam-Relevant Points
- APIService name format is strictly `"version.group"` (e.g., `v1.apps`)
- The two **required** spec fields are `groupPriorityMinimum` and `versionPriority`
- Only HTTPS is supported; `insecureSkipTLSVerify` exists but using `caBundle` is strongly preferred
- Recommended priority values: core `*.k8s.io` groups at 18000, PaaS platforms (OpenShift) at 2000s
- Service port defaults to **443** if not specified
- The `/status` subresource is separately accessible for read and update operations
- `fieldValidation=Strict` rejects requests with unknown or duplicate fields (useful for CI/CD validation)
- Watch endpoints are **deprecated** in favor of list operations with the `watch` query parameter

