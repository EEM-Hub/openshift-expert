---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/cloudprivateipconfig-cloud-network-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-cloudprivate.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:25



## Overview

CloudPrivateIPConfig is an OpenShift CRD (`cloud.network.openshift.io/v1`) that manages the assignment of private IP addresses to the primary NIC of cloud VMs. It is used internally by the network plugin to map a specific private IP address to a Kubernetes node. The CR's name must be the requested private IP address (IPv4 or IPv6). This is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **Purpose**: Assigns private IP addresses to cloud VM NICs by associating an IP with a specific Kubernetes node
- **Managed by network plugin**: Not intended for direct user manipulation; cluster-admin changes are overwritten on the next reconciliation cycle
- **CR naming convention**: The CR name must be the requested private IP address itself (supports both IPv4 and IPv6)
- **Spec vs Status pattern**: `.spec` represents the desired state (set by network plugin), `.status` represents the current/observed state (set by the controller)
- **Spec fields**: `.spec.node` — the target node name (from `node.metadata.name`)
- **Status fields**: `.status.node` — the current node assignment; `.status.conditions[]` — standard Kubernetes conditions tracking assignment state
- **Standard conditions**: Uses `metav1.Condition` with required fields: `lastTransitionTime`, `message`, `reason`, `status`, `type`
- **Cluster-scoped resource**: No namespace in the API paths — it is cluster-wide

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET    /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs
POST   /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs
DELETE /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs

# Individual resource operations
GET    /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs/{name}
PUT    /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs/{name}
PATCH  /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs/{name}
DELETE /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs/{name}

# Status subresource
GET    /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs/{name}/status
PUT    /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs/{name}/status
PATCH  /apis/cloud.network.openshift.io/v1/cloudprivateipconfigs/{name}/status
```

**Query parameters** for write operations: `dryRun` (value: `All`), `fieldValidation` (`Ignore`, `Warn`, `Strict`)

## Relationships

- **Network plugin (OVN-Kubernetes)**: Primary consumer; uses this CRD to manage cloud IP assignments for features like EgressIP
- **Cloud provider integration**: Works with the underlying IaaS (AWS, Azure, GCP) to attach private IPs to VM NICs
- **EgressIP**: CloudPrivateIPConfig is the implementation mechanism for EgressIP on cloud platforms — when an EgressIP is assigned to a node, a corresponding CloudPrivateIPConfig is created
- **Node objects**: References nodes by `node.metadata.name`
- **Kubernetes Conditions API**: Uses standard `metav1.Condition` pattern for status reporting

## Exam-Relevant Points

- CloudPrivateIPConfig is a **cluster-scoped**, internally-managed CRD — users should not edit it directly
- The **CR name must be the IP address** being requested
- It is part of the `cloud.network.openshift.io/v1` API group
- Changes made by cluster-admins are **overwritten by the network plugin** on next reconciliation
- This CRD supports both **IPv4 and IPv6** addresses
- It is the underlying mechanism for **EgressIP on cloud platforms**
- Compatibility Level 1: stable for minimum 12 months or 3 minor releases

