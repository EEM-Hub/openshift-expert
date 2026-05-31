---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/hardware_networks/using-pod-level-bonding
source: sources/en-documentation-openshift_container_platform-417-html-hardware_networks-using-p.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:22

## Overview
Pod-level bonding in OpenShift allows creating bond interfaces inside pods by combining multiple SR-IOV virtual function interfaces. This provides high availability and increased throughput for workloads running in containers, particularly when bonding SR-IOV virtual functions from different physical functions on the host.

## Key Concepts
- **Pod-level bonding** aggregates multiple network interfaces into a single logical "bonded" interface inside a pod
- **Bond-CNI** is the Container Network Interface plugin that brings bonding capability into containers
- OpenShift **only supports Bond-CNI using SR-IOV virtual functions** — other CNIs or interface types are not supported
- The SR-IOV Network Operator provides the SR-IOV CNI plugin needed to manage virtual functions
- **Supported bonding modes**: `balance-rr` (0), `active-backup` (1), `balance-xor` (2)
- For `balance-rr` or `balance-xor` modes, SR-IOV VF `trust` mode must be set to `on`
- `failOverMac` is **mandatory** for `active-backup` mode and must be set to `1`
- `linksInContainer: true` is required — tells Bond CNI to find interfaces inside the container (not on the host)
- The `linkState` must be set to default value `auto` for SR-IOV virtual functions
- Multus auto-names attached interfaces as `net1`, `net2`, `net3`, etc.

## Commands and Syntax

**Bond NetworkAttachmentDefinition:**
```yaml
apiVersion: "k8s.cni.cncf.io/v1"
kind: NetworkAttachmentDefinition
metadata:
  name: bond-net1
  namespace: demo
spec:
  config: '{
    "type": "bond",
    "cniVersion": "0.3.1",
    "name": "bond-net1",
    "mode": "active-backup",
    "failOverMac": 1,
    "linksInContainer": true,
    "miimon": "100",
    "mtu": 1500,
    "links": [{"name": "net1"}, {"name": "net2"}],
    "ipam": { "type": "host-local", "subnet": "10.56.217.0/24" }
  }'
```

**Pod annotation referencing SR-IOV + bond networks:**
```yaml
annotations:
  k8s.v1.cni.cncf.io/networks: demo/sriovnet1, demo/sriovnet2, demo/bond-net1
```

**Custom bond interface name** (append `@name`):
```yaml
k8s.v1.cni.cncf.io/networks: demo/sriovnet1, demo/sriovnet2, demo/bond-net1@bond0
```

**Verify with:** `oc rsh -n demo bondpod1` then `ip a`

## Relationships
- **SR-IOV Network Operator**: Must be installed first; creates NetworkAttachmentDefinitions from SR-IOV network/policy resources
- **Multus CNI**: Handles attaching multiple network interfaces to pods; names interfaces automatically
- **NetworkAttachmentDefinition**: Three are needed — two for SR-IOV VFs, one for the bond
- **SR-IOV policies and networks**: Must create one SR-IOV network and policy per interface before bonding

## Exam-Relevant Points
- Bond-CNI in OpenShift is **only supported with SR-IOV virtual functions** (not other CNI types)
- Only three bonding modes are supported: `balance-rr`, `active-backup`, `balance-xor`
- `linksInContainer: true` is required for SR-IOV + Multus integration
- `failOverMac: 1` is mandatory for `active-backup` mode
- `trust` mode must be `on` for `balance-rr` and `balance-xor` modes
- The pod annotation must list all three networks: two SR-IOV + one bond
- Interface naming is automatic (`net1`, `net2`, `net3`...) unless overridden with `@name` suffix
- The `type` field in the bond NAD config is always `"bond"`

