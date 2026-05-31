---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/overlappingrangeipreservation-whereabouts-cni-cncf-io-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-overlappingr.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:32



## Overview
The OverlappingRangeIPReservation is a custom resource in OpenShift belonging to the Whereabouts CNI plugin (`whereabouts.cni.cncf.io/v1alpha1`). It tracks IP address reservations across overlapping IP ranges used by multiple NetworkAttachmentDefinitions, preventing IP address conflicts when different networks share the same IP address range.

## Key Concepts
- **API Group/Version**: `whereabouts.cni.cncf.io/v1alpha1`
- **Kind**: `OverlappingRangeIPReservation`
- **Type**: `object` with required field `spec`
- **Purpose**: Reserves IP addresses to prevent collisions when multiple network definitions use overlapping IP ranges
- **Namespace-scoped resource**: API endpoints operate within namespaces
- The `.spec` requires a `podref` field (string) identifying which pod holds the reservation
- Optional spec fields: `containerid` (string) and `ifname` (string, interface name)

## Commands and Syntax
```bash
# List all OverlappingRangeIPReservations cluster-wide
GET /apis/whereabouts.cni.cncf.io/v1alpha1/overlappingrangeipreservations

# List within a namespace
GET /apis/whereabouts.cni.cncf.io/v1alpha1/namespaces/{namespace}/overlappingrangeipreservations

# Create a reservation
POST /apis/whereabouts.cni.cncf.io/v1alpha1/namespaces/{namespace}/overlappingrangeipreservations

# Read/update/delete a specific reservation
GET|PUT|PATCH|DELETE /apis/whereabouts.cni.cncf.io/v1alpha1/namespaces/{namespace}/overlappingrangeipreservations/{name}
```

Supports `dryRun` and `fieldValidation` query parameters on mutating operations.

## Relationships
- **Whereabouts CNI plugin**: This is the IPAM (IP Address Management) plugin that creates and manages these reservation objects
- **NetworkAttachmentDefinition**: Whereabouts is configured as the IPAM backend in NADs; overlapping range reservations prevent conflicts across NADs sharing IP ranges
- **Multus CNI**: Whereabouts typically runs under Multus for secondary network interfaces
- **IPPool**: Related Whereabouts CRD that defines the actual IP ranges; OverlappingRangeIPReservation works alongside IPPool resources

## Exam-Relevant Points
- Whereabouts is the IPAM plugin that handles overlapping IP range management in OpenShift
- The `podref` field is **required** in the spec — it ties the reservation to a specific pod
- This resource is namespace-scoped (not cluster-scoped)
- The API group is `whereabouts.cni.cncf.io` at version `v1alpha1` (alpha API)
- These reservations are automatically managed by the Whereabouts plugin; manual creation is uncommon but possible
- Understanding that overlapping ranges across multiple NetworkAttachmentDefinitions require special IPAM handling is a key networking concept

