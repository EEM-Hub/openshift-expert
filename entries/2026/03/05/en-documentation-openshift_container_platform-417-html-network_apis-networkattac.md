---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis/networkattachmentdefinition-k8s-cni-cncf-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-network_apis-networkattac.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:31



## Overview
NetworkAttachmentDefinition (NAD) is a Custom Resource Definition (CRD) in OpenShift Container Platform defined by the Network Plumbing Working Group under the API group `k8s.cni.cncf.io/v1`. It expresses the intent for attaching pods to one or more additional logical or physical networks beyond the default cluster network, enabling multi-network (Multus) configurations.

## Key Concepts
- **CRD from Network Plumbing Working Group** — not an OpenShift-proprietary resource; it follows the multi-net-spec standard
- **API Group/Version**: `k8s.cni.cncf.io/v1`
- **Purpose**: Declare additional network interfaces that can be attached to pods
- **Namespace-scoped resource** — created within a specific namespace and referenced by pods in that namespace
- **Spec contains a single key field**: `config` — a JSON-formatted CNI configuration string
- The `config` field holds the full CNI plugin configuration (e.g., bridge, macvlan, SR-IOV, IPAM settings)
- Standard Kubernetes metadata (`apiVersion`, `kind`, `metadata`) applies

## Commands and Syntax

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/k8s.cni.cncf.io/v1/network-attachment-definitions` | GET (list all) |
| `/apis/k8s.cni.cncf.io/v1/namespaces/{namespace}/network-attachment-definitions` | GET, POST, DELETE (collection) |
| `/apis/k8s.cni.cncf.io/v1/namespaces/{namespace}/network-attachment-definitions/{name}` | GET, PUT, PATCH, DELETE |

**Request parameters for create/update:**
- `dryRun` — set to `All` to validate without persisting
- `fieldValidation` — `Ignore` (default pre-v1.23), `Warn` (default v1.23+), or `Strict` (reject unknown/duplicate fields)

**Typical YAML structure:**
```yaml
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: my-network
  namespace: my-namespace
spec:
  config: '{ "cniVersion": "0.3.1", "type": "bridge", "bridge": "mybr0", "ipam": { "type": "host-local", "subnet": "10.10.0.0/24" } }'
```

## Relationships
- **Multus CNI**: NADs are the mechanism through which Multus attaches additional networks to pods; Multus is the meta-plugin that reads NAD references
- **Pod annotations**: Pods reference NADs via `k8s.v1.cni.cncf.io/networks` annotation
- **CNI plugins**: The `config` field specifies which CNI plugin to use (bridge, macvlan, SR-IOV, etc.)
- **SR-IOV Network Operator**: Automatically creates NADs when SriovNetwork CRs are defined
- **OpenShift SDN / OVN-Kubernetes**: NADs provide secondary networks alongside the primary cluster network managed by these plugins

## Exam-Relevant Points
- NAD API group is `k8s.cni.cncf.io/v1` — not an OpenShift-specific API group
- NADs are **namespace-scoped**, not cluster-scoped
- The `spec.config` field is a **JSON string** (not a nested object) containing CNI configuration
- NADs enable **multiple network interfaces** on pods (secondary/additional networks)
- Standard CRUD operations are supported; DELETE can target individual resources or entire collections within a namespace
- `fieldValidation: Strict` will reject requests with unknown or duplicate fields — useful for catching configuration errors

