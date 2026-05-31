---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/managing-machines-with-the-cluster-api
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-managi.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:09

## Overview
The Cluster API is an upstream Kubernetes project integrated into OpenShift Container Platform 4.17 as a **Technology Preview** feature. It provides an alternative to the Machine API for creating and managing compute machine sets and compute machines on AWS, Google Cloud, RHOSP, and VMware vSphere clusters. The Cluster CAPI Operator manages the lifecycle of Cluster API resources in the `openshift-cluster-api` namespace.

## Key Concepts
- **Cluster API** is an alternative/addition to the **Machine API** for machine management
- Managed by the **Cluster CAPI Operator**, which runs in the `openshift-cluster-api` namespace (vs `openshift-machine-api` for Machine API)
- Four **primary resources** must be created manually:
  - **Cluster** — represents the managed cluster
  - **Infrastructure cluster** — provider-specific shared properties (region, subnets)
  - **Machine template** — provider-specific machine properties
  - **Machine set** — group of machines (analogous to ReplicaSets for pods)
- **Machine** — fundamental unit describing the host for a node, created from templates
- Supported providers: **AWS**, **Google Cloud**, **RHOSP**, **VMware vSphere**
- Requires enabling the `TechPreviewNoUpgrade` feature set (irreversible, blocks minor version updates)

## Commands and Syntax

**Get cluster ID:**
```bash
oc get infrastructure cluster -o jsonpath='{.status.infrastructureName}'
```

**Create Cluster resource:**
```yaml
apiVersion: cluster.x-k8s.io/v1beta1
kind: Cluster
metadata:
  name: <cluster_name>
  namespace: openshift-cluster-api
spec:
  infrastructureRef:
    apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
    kind: <infrastructure_kind>  # AWSCluster | GCPCluster | OpenStackCluster | VSphereCluster
    name: <cluster_name>
    namespace: openshift-cluster-api
```

**Infrastructure kind values by provider:**
| Provider | Kind | API Version |
|----------|------|-------------|
| AWS | `AWSCluster` / `AWSMachineTemplate` | `v1beta2` |
| Google Cloud | `GCPCluster` / `GCPMachineTemplate` | `v1beta1` |
| RHOSP | `OpenStackCluster` / `OpenStackMachineTemplate` | `v1beta1` |
| vSphere | `VSphereCluster` / `VSphereMachineTemplate` | `v1beta1` |

**Create MachineSet:**
```yaml
apiVersion: cluster.x-k8s.io/v1beta1
kind: MachineSet
metadata:
  name: <machine_set_name>
  namespace: openshift-cluster-api
spec:
  clusterName: <cluster_name>
  replicas: 1
  selector:
    matchLabels:
      test: example
  template:
    metadata:
      labels:
        test: example
    spec: ...
```

**Verification commands:**
```bash
oc get cluster
oc get machineset -n openshift-cluster-api
oc get machine -n openshift-cluster-api
oc get node
```

**Modifying machine templates:** Create a new template with changes, then update the MachineSet to reference the new template (immutable pattern).

## Relationships
- **Machine API vs Cluster API**: Cluster API is an alternative; both can coexist but migration between them is not supported
- **Feature Gates**: Requires `TechPreviewNoUpgrade` feature set enabled
- **Cluster CAPI Operator**: The operator that installs and manages Cluster API components
- **`oc` CLI behavior**: When Cluster API is enabled, `oc` commands prioritize Cluster API objects over Machine API objects (potential confusion point)
- **Namespaces**: Cluster API uses `openshift-cluster-api`; Machine API uses `openshift-machine-api`

## Exam-Relevant Points
- Cluster API is **Technology Preview only** — not for production use
- Enabling `TechPreviewNoUpgrade` is **irreversible** and **blocks minor version updates**
- Cluster API **cannot manage control plane machines** — only compute machines
- All primary resources must be created **manually** in `openshift-cluster-api` namespace
- The creation order matters: Cluster → Infrastructure → Machine Template → MachineSet
- AWS uses API version `v1beta2`; GCP, RHOSP, and vSphere use `v1beta1`
- Cluster resource `PHASE` should show `Provisioned` when ready
- MachineSet is ready when `REPLICAS` and `AVAILABLE` values match
- Cannot migrate existing Machine API machine sets to Cluster API machine sets
- Full feature parity with Machine API is **not** available

