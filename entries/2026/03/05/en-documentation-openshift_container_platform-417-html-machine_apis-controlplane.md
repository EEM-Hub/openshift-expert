---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/controlplanemachineset-machine-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-controlplane.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:01

## Overview
The ControlPlaneMachineSet (CPMS) is a Kubernetes custom resource (`machine.openshift.io/v1`) that ensures a specified number of control plane machine replicas are running at any given time. It provides declarative management of control plane nodes, including update strategies, failure domain balancing across availability zones, and lifecycle hooks — analogous to how a Deployment manages worker pods, but specifically for control plane machines.

## Key Concepts

- **Replicas**: Immutable after cluster installation; only valid values are **3 or 5** control plane nodes
- **State**: Can be `Active` or `Inactive`. Once set to Active, it **cannot be made Inactive** — the resource must be deleted instead
- **Strategy types**: `RollingUpdate` (default) or `OnDelete` — controls how machines are updated when ProviderSpec changes
- **Selector**: Label selector identifying which Machines the CPMS manages; must match template labels; **immutable after creation**
- **MachineType**: Currently only valid value is `machines_v1beta1_machine_openshift_io`
- **Required labels** on template metadata: `machine.openshift.io/cluster-api-machine-role: master`, `machine.openshift.io/cluster-api-machine-type: master`, and `machine.openshift.io/cluster-api-cluster: <cluster-name>`
- **Failure Domains**: Platform-specific availability zone configuration for balancing control plane machines; supported platforms: **AWS, Azure, GCP, OpenStack, vSphere, Nutanix**
- **Lifecycle Hooks**: `preDrain` (blocks draining and all subsequent events) and `preTerminate` (blocks termination, actioned after drain); each requires a `name` and `owner`
- **Compatibility Level 1**: Stable within a major release for minimum 12 months or 3 minor releases

## Commands and Syntax

```yaml
apiVersion: machine.openshift.io/v1
kind: ControlPlaneMachineSet
metadata:
  name: cluster
  namespace: openshift-machine-api
spec:
  replicas: 3  # immutable; only 3 or 5
  state: Active
  strategy:
    type: RollingUpdate  # or OnDelete
  selector:
    matchLabels:
      machine.openshift.io/cluster-api-machine-role: master
      machine.openshift.io/cluster-api-machine-type: master
      machine.openshift.io/cluster-api-cluster: <cluster-name>
  template:
    machineType: machines_v1beta1_machine_openshift_io
    machines_v1beta1_machine_openshift_io:
      metadata:
        labels:
          machine.openshift.io/cluster-api-machine-role: master
          machine.openshift.io/cluster-api-machine-type: master
          machine.openshift.io/cluster-api-cluster: <cluster-name>
      failureDomains:
        platform: AWS  # AWS | Azure | GCP | OpenStack | VSphere | Nutanix
        aws:
        - placement:
            availabilityZone: us-east-1a
          subnet:
            type: Filters
            filters:
            - name: "tag:Name"
              values: ["subnet-cp-1a"]
      spec:
        providerSpec:
          value:
            # Platform-specific provider configuration
```

**Failure domain examples by platform:**
- **AWS**: `placement.availabilityZone` + `subnet` (by ARN, ID, or filters)
- **Azure**: `zone` (required) + optional `subnet`
- **GCP**: `zone` (required)
- **OpenStack**: `availabilityZone` + optional `rootVolume` (with `volumeType` required)
- **vSphere/Nutanix**: `name` referencing failure domains defined in `config.openshift.io/Infrastructure`

## Relationships

- **Machine API**: CPMS manages Machine objects from `v1beta1.machine.openshift.io`
- **Infrastructure resource** (`config.openshift.io/Infrastructure`): vSphere and Nutanix failure domains are defined here and referenced by name
- **Cluster Autoscaler**: Uses `providerID` to correlate machines with nodes
- **etcd**: Lifecycle hooks reference `clusteroperator/etcd` as an example owner — etcd quorum is a key reason for controlled control plane updates
- **Node objects**: Machine spec metadata (labels, annotations, taints) autopopulates the corresponding Node

## Exam-Relevant Points

- CPMS replicas field is **immutable** and only supports **3 or 5** — this is a hard constraint
- Once Active, a CPMS **cannot be made Inactive** — it must be deleted
- Default update strategy is **RollingUpdate**; alternative is **OnDelete**
- The selector is **immutable after creation** and must match template labels
- Template labels **must** include `machine.openshift.io/cluster-api-machine-role: master` and `machine.openshift.io/cluster-api-machine-type: master`
- Failure domains are platform-specific and are **merged into the ProviderSpec** at machine creation time
- Supported failure domain platforms: AWS, Azure, GCP, OpenStack, vSphere, Nutanix
- **preDrain** hooks block draining AND all subsequent lifecycle events; **preTerminate** hooks only block termination (after drain completes)
- The CPMS API group is `machine.openshift.io/v1` (v1, not v1beta1 — the machines themselves are v1beta1)

