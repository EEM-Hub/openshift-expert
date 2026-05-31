---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/autoscale_apis/machineautoscaler-autoscaling-openshift-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-autoscale_apis-machineaut.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:29



## Overview
The MachineAutoscaler is an OpenShift-specific custom resource (API group `autoscaling.openshift.io/v1beta1`) that defines scaling constraints for machine-level resources (MachineSets). It specifies minimum and maximum replica counts for a referenced scalable target, enabling the cluster autoscaler to automatically adjust the number of machines in a MachineSet based on workload demand.

## Key Concepts
- **MachineAutoscaler** is a namespaced, OpenShift-specific CR — not a upstream Kubernetes resource
- API group: `autoscaling.openshift.io/v1beta1` (note: still beta)
- The `.spec` has three **required** fields: `minReplicas`, `maxReplicas`, and `scaleTargetRef`
- `scaleTargetRef` points to the scalable resource (typically a MachineSet) by `kind` and `name`; both are required
- `scaleTargetRef` does **not** include a namespace — scalable resources are expected to exist in the **same namespace**
- `.status.lastTargetRef` tracks the most recently observed scalable resource reference
- The resource is of type `object` at the top level

## Commands and Syntax
**API Endpoints:**
```
# List all MachineAutoscalers cluster-wide
GET /apis/autoscaling.openshift.io/v1beta1/machineautoscalers

# Namespaced CRUD operations
GET    /apis/autoscaling.openshift.io/v1beta1/namespaces/{namespace}/machineautoscalers
POST   /apis/autoscaling.openshift.io/v1beta1/namespaces/{namespace}/machineautoscalers
DELETE /apis/autoscaling.openshift.io/v1beta1/namespaces/{namespace}/machineautoscalers

# Individual resource operations
GET    /apis/autoscaling.openshift.io/v1beta1/namespaces/{namespace}/machineautoscalers/{name}
PUT    /apis/autoscaling.openshift.io/v1beta1/namespaces/{namespace}/machineautoscalers/{name}
PATCH  /apis/autoscaling.openshift.io/v1beta1/namespaces/{namespace}/machineautoscalers/{name}
DELETE /apis/autoscaling.openshift.io/v1beta1/namespaces/{namespace}/machineautoscalers/{name}

# Status subresource
GET    .../machineautoscalers/{name}/status
PUT    .../machineautoscalers/{name}/status
PATCH  .../machineautoscalers/{name}/status
```

**Example resource structure:**
```yaml
apiVersion: autoscaling.openshift.io/v1beta1
kind: MachineAutoscaler
metadata:
  name: worker-us-east-1a
  namespace: openshift-machine-api
spec:
  minReplicas: 1
  maxReplicas: 12
  scaleTargetRef:
    apiVersion: machine.openshift.io/v1beta1
    kind: MachineSet
    name: worker-us-east-1a
```

**Query parameters for mutating operations:**
- `dryRun=All` — process all stages without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), or `Strict`

## Relationships
- **ClusterAutoscaler**: The MachineAutoscaler works in conjunction with the ClusterAutoscaler; the ClusterAutoscaler must be enabled for MachineAutoscalers to take effect
- **MachineSet**: The primary target of `scaleTargetRef` — MachineAutoscaler controls how many replicas a MachineSet can scale to
- **Machine API**: Part of the `openshift-machine-api` namespace ecosystem alongside Machines, MachineSets, and MachineHealthChecks
- **HorizontalPodAutoscaler (HPA)**: Complementary — HPA scales pods, MachineAutoscaler scales the underlying nodes to accommodate pod demand

## Exam-Relevant Points
- The three **required** spec fields are `minReplicas`, `maxReplicas`, and `scaleTargetRef`
- The `scaleTargetRef` requires `kind` and `name` (not namespace — must be same namespace)
- API group is `autoscaling.openshift.io/v1beta1` — distinct from upstream `autoscaling/v1`
- MachineAutoscaler is **namespaced** (typically `openshift-machine-api`)
- The status subresource is separately accessible (GET/PUT/PATCH) from the main resource
- `minReplicas` sets the floor — the autoscaler will not scale below this even if machines are idle
- `maxReplicas` sets the ceiling — prevents runaway scaling costs
- The cluster-wide list endpoint exists without namespace for cross-namespace visibility

