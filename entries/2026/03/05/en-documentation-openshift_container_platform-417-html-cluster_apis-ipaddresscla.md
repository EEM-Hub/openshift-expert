---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cluster_apis/ipaddressclaim-ipam-cluster-x-k8s-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-cluster_apis-ipaddresscla.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:43



## Overview

The IPAddressClaim resource (`ipam.cluster.x-k8s.io/v1beta1`) is a Cluster API IPAM resource used in OpenShift Container Platform 4.17 to request IP addresses from an IP address pool. It follows a claim/allocation pattern where a user creates a claim referencing a pool, and the IPAM controller fulfills it by creating an IPAddress object and linking it back via the status.

## Key Concepts

- **IPAddressClaim** is a namespaced resource in the `ipam.cluster.x-k8s.io/v1beta1` API group
- Follows a **claim-based allocation model**: you create a claim referencing a pool, and the system allocates an address
- **spec.poolRef** (required) references the IP pool to allocate from; requires `kind` and `name`, with optional `apiGroup` for non-core resources
- **status.addressRef** points to the resulting IPAddress object created to fulfill the claim
- **status.conditions** follows the standard Cluster API condition pattern with fields: `type`, `status`, `severity`, `reason`, `message`, `lastTransitionTime`
- Condition `severity` is only set when `Status=False`
- The resource type is `object`

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/ipam.cluster.x-k8s.io/v1beta1/ipaddressclaims` | GET (list all) |
| `/apis/ipam.cluster.x-k8s.io/v1beta1/namespaces/{namespace}/ipaddressclaims` | GET, POST, DELETE (collection) |
| `/apis/ipam.cluster.x-k8s.io/v1beta1/namespaces/{namespace}/ipaddressclaims/{name}` | GET, PUT, PATCH, DELETE |
| `.../ipaddressclaims/{name}/status` | GET, PUT, PATCH |

**Create/Update parameters:**
- `dryRun=All` — process all dry run stages without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict` (reject unknown/duplicate fields)

## Relationships

- **IPAddress** — the object created to fulfill a claim (referenced via `status.addressRef`)
- **IP Pool resources** — referenced via `spec.poolRef`; the pool kind/apiGroup determines which IPAM provider handles the claim
- **Cluster API (CAPI)** — IPAddressClaim is part of the Cluster API IPAM contract (`cluster.x-k8s.io`), used by machine infrastructure providers to request static IPs during provisioning
- **Infrastructure providers** — vSphere and other providers that need static IP assignment use IPAddressClaim during machine creation

## Exam-Relevant Points

- API group is `ipam.cluster.x-k8s.io/v1beta1` — not a core OpenShift API but a Cluster API extension
- `spec.poolRef` is the only required spec field; both `kind` and `name` are required within it
- The claim/allocation pattern: claim → controller allocates → `status.addressRef` populated
- IPAddressClaim is **namespaced** (endpoints include `{namespace}`)
- Condition required fields: `lastTransitionTime`, `status`, `type`
- `fieldValidation=Strict` rejects unknown or duplicate fields with a BadRequest error

