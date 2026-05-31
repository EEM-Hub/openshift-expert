---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/ippool-whereabouts-cni-cncf-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-ippool-where.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:30



## Overview
The IPPool resource (`whereabouts.cni.cncf.io/v1alpha1`) is a Custom Resource in OpenShift that manages IP address pools used by the Whereabouts CNI plugin. It tracks IP address allocations within a defined CIDR range, mapping allocated IPs to their owning pods/containers.

## Key Concepts
- **IPPool** is a namespaced custom resource belonging to the `whereabouts.cni.cncf.io` API group at version `v1alpha1`
- The **Whereabouts CNI plugin** provides IPAM (IP Address Management) for secondary/additional pod networks
- Each IPPool defines a **range** (CIDR notation, RFC 4632/4291) and tracks **allocations** within that range
- **Allocations** use index-based mapping — the allocation index corresponds directly to the IP offset within the CIDR range
- Each **IPAllocation** tracks: `id` (required), `podref` (required), and `ifname` (optional) — linking an IP back to a specific pod and interface

## Commands and Syntax
```bash
# List all IPPools across namespaces
GET /apis/whereabouts.cni.cncf.io/v1alpha1/ippools

# List IPPools in a namespace
GET /apis/whereabouts.cni.cncf.io/v1alpha1/namespaces/{namespace}/ippools

# Create an IPPool
POST /apis/whereabouts.cni.cncf.io/v1alpha1/namespaces/{namespace}/ippools

# Get/Update/Delete a specific IPPool
GET|PUT|PATCH|DELETE /apis/whereabouts.cni.cncf.io/v1alpha1/namespaces/{namespace}/ippools/{name}
```

Spec structure:
```yaml
apiVersion: whereabouts.cni.cncf.io/v1alpha1
kind: IPPool
metadata:
  name: <name>
  namespace: <namespace>
spec:
  range: "192.168.1.0/24"       # Required: CIDR notation
  allocations:                    # Required: map of index to allocation
    "0":
      id: "<allocation-id>"
      podref: "<namespace/pod-name>"
      ifname: "net1"
```

## Relationships
- **Whereabouts CNI plugin**: IPPool is the backend storage mechanism for Whereabouts IPAM; the plugin creates/updates these resources automatically
- **NetworkAttachmentDefinition**: Whereabouts is configured as the IPAM plugin in a `NetworkAttachmentDefinition`, which references the IP range that maps to IPPool resources
- **Multus CNI**: Whereabouts is typically used with Multus for additional/secondary network interfaces on pods
- **OverlappingRangeIPReservation**: A sibling CRD in the Whereabouts API that handles overlapping range scenarios

## Exam-Relevant Points
- IPPool belongs to API group `whereabouts.cni.cncf.io/v1alpha1` — know the full API group path
- The `range` field uses **CIDR notation** per RFC 4632 (IPv4) and RFC 4291 (IPv6)
- Both `allocations` and `range` are **required** fields in the spec
- Each allocation requires `id` and `podref`; `ifname` is optional
- IPPool is a **namespaced** resource (not cluster-scoped)
- The API supports `dryRun` and `fieldValidation` parameters on mutating operations
- Whereabouts provides **cluster-wide IPAM** for secondary networks, preventing IP conflicts across nodes

