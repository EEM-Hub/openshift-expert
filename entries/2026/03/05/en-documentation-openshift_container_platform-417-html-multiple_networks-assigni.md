---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/multiple_networks/assigning-a-secondary-network-to-a-vrf
source: sources/en-documentation-openshift_container_platform-417-html-multiple_networks-assigni.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:21

## Overview
This page describes how to configure a secondary network for a Virtual Routing and Forwarding (VRF) domain in OpenShift Container Platform using the CNI VRF plugin. The VRF plugin creates a virtual network associated with a specified physical interface, enabling workload isolation, improved security, and multi-tenancy through separate routing tables.

## Key Concepts
- **VRF (Virtual Routing and Forwarding)**: Creates isolated network paths with unique routing tables per tenant/workload
- The CNI VRF plugin creates a virtual network associated with a physical interface
- Benefits: workload isolation, improved security, multi-tenancy via network segmentation
- Applications using VRFs **must bind to a specific device** using `SO_BINDTODEVICE` socket option (requires `CAP_NET_RAW` capability)
- `ip vrf exec` is **not supported** in OpenShift pods — applications must bind directly to the VRF interface
- VRF functions correctly **only** when the resource is of type `netdevice`
- The Cluster Network Operator (CNO) manages secondary network definitions and automatically creates `NetworkAttachmentDefinition` CRs
- **Do not manually edit** `NetworkAttachmentDefinition` CRs managed by the CNO

## Commands and Syntax

**Network CR with VRF plugin** (chained CNI config):
```yaml
apiVersion: operator.openshift.io/v1
kind: Network
metadata:
  name: cluster
spec:
  additionalNetworks:
    - name: test-network-1
      namespace: additional-network-1
      type: Raw
      rawCNIConfig: '{
        "cniVersion": "0.3.1",
        "name": "macvlan-vrf",
        "plugins": [
          {
            "type": "macvlan",
            "master": "eth1",
            "ipam": {
              "type": "static",
              "addresses": [{"address": "191.168.1.23/24"}]
            }
          },
          {
            "type": "vrf",
            "vrfname": "vrf-1",
            "table": 1001
          }
        ]
      }'
```

**VRF plugin parameters**:
- `type`: Must be `"vrf"`
- `vrfname`: Name of the VRF; created automatically if it doesn't exist in the pod
- `table`: Optional routing table ID; auto-assigned if omitted

**Plugin list ordering**: First item = underlying secondary network (e.g., macvlan); second item = VRF plugin config.

**Pod annotation to attach to VRF network**:
```yaml
annotations:
  k8s.v1.cni.cncf.io/networks: '[{"name": "test-network-1"}]'
```

**Verification commands**:
```bash
oc create -f additional-network-attachment.yaml
oc get network-attachment-definitions -n <namespace>
ip vrf show          # inside pod — shows VRF interface and routing table ID
ip link              # inside pod — confirms VRF is controller (master) for secondary interface
```

## Relationships
- **CNI plugin chaining**: VRF plugin is chained after a base network plugin (macvlan, ipvlan, etc.)
- **Cluster Network Operator (CNO)**: Manages the lifecycle of `NetworkAttachmentDefinition` CRs from the `Network` CR
- **Secondary/additional networks**: VRF is configured as part of the additional networks feature
- **Multi-tenancy**: Connects to broader OpenShift network isolation and segmentation strategies
- **NetworkAttachmentDefinition**: The CRD (from Multus) that defines how pods attach to secondary networks

## Exam-Relevant Points
- VRF plugin `type` must be set to `"vrf"` and must be the **second** plugin in a chained CNI config
- Applications must use `SO_BINDTODEVICE` (not `ip vrf exec`) to bind to VRF interfaces in pods
- `SO_BINDTODEVICE` requires `CAP_NET_RAW` capability
- VRF only works with resource type `netdevice`
- The `table` parameter is optional — CNI auto-assigns a free routing table ID if omitted
- If the VRF doesn't exist in the pod, the CNI plugin creates it automatically
- Never manually edit CNO-managed `NetworkAttachmentDefinition` CRs
- The Network CR uses `rawCNIConfig` with `type: Raw` for VRF plugin configuration

