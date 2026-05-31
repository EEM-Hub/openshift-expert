---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/operator-apis
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-operator-ap.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:14

## Overview
This page catalogs all Operator API custom resources in OpenShift Container Platform 4.17 under the `operator.openshift.io` API group (and related groups). These are the configuration objects that OpenShift operators watch to manage core cluster components — from authentication and networking to storage and etcd. Each resource is a singleton (typically named `cluster`) that controls one operator's behavior.

## Key Concepts
- **Operator APIs** are custom resources that configure OpenShift's built-in operators — they are the control surface for cluster infrastructure components.
- All listed resources are **Type `object`** and most are **Compatibility level 1** (stable within a major release for 12+ months or 3 minor releases).
- **Exception**: `ImageContentSourcePolicy` is **Compatibility level 4** (v1alpha1) — no compatibility guarantees; not for long-term use.
- The primary API group is `operator.openshift.io/v1`, with additional groups:
  - `imageregistry.operator.openshift.io/v1` — image registry Config and ImagePruner
  - `samples.operator.openshift.io/v1` — samples Config
  - `ingress.operator.openshift.io/v1` — DNSRecord
  - `network.operator.openshift.io/v1` — OperatorPKI
- **OperatorPKI** is an internal-only simple CA used by the Cluster Network Operator (CNO). CA cert validity: 10 years (rotated after 9). Target cert validity: 6 months (rotated after 3).
- **DNSRecord** is internal to OpenShift operators — cluster admin manipulation is not supported. Supports `DNSManagementPolicy: Unmanaged`.
- **IngressController** creates ingress controller deployments for external traffic; updates may disrupt public-facing connections.

## Commands and Syntax
No direct CLI commands on this page — these are API reference entries. Typical interaction:

```bash
# List operator API resources
oc api-resources --api-group=operator.openshift.io

# View a specific operator config
oc get etcd cluster -o yaml
oc get ingresscontroller default -n openshift-ingress-operator -o yaml
oc get configs.imageregistry.operator.openshift.io cluster -o yaml

# Edit operator configuration
oc edit dns.operator.openshift.io/default
```

## Relationships
- **Cluster Operators ↔ Operator APIs**: Each Operator API resource corresponds to a ClusterOperator (viewable via `oc get clusteroperators`).
- **DNS operator** manages CoreDNS, implementing the Kubernetes DNS-based service discovery spec.
- **Network operator** consumes the `Network` resource to configure cluster networking (CNI plugin, pod/service CIDRs).
- **Config (operator.openshift.io)** handles initial cluster configuration and cloud config synchronization for AWS/Azure.
- **ClusterCSIDriver** ties to the CSI driver framework; object name must match the CSI driver name.
- **CSISnapshotController** manages volume snapshot capabilities.
- **MachineConfiguration** connects to MCO, MachineConfig, and MachineConfigPool resources.
- **ServiceCA** relates to service serving certificates used across the cluster.

## Exam-Relevant Points
- Know the API group `operator.openshift.io/v1` and that most operator configs are **singleton objects named `cluster`**.
- `ImageContentSourcePolicy` is **v1alpha1** with **no compatibility guarantee** (level 4) — distinguish it from stable APIs.
- The **image registry operator** uses `configs.imageregistry.operator.openshift.io` (not `operator.openshift.io`).
- **IngressController** is the resource that controls HAProxy router deployments — updating it can cause traffic disruption.
- **DNS operator** manages **CoreDNS** (not kube-dns).
- **OperatorPKI** certificate rotation: CA rotates after 9 years (10-year validity), target cert rotates after 3 months (6-month validity).
- **DNSRecord** resources are operator-internal — admins should not modify them directly.
- The **Config operator** (`operator.openshift.io`) handles cloud configuration synchronization specifically for **AWS and Azure**.
- **Compatibility level 1** means stable for at least 12 months or 3 minor releases, whichever is longer.

