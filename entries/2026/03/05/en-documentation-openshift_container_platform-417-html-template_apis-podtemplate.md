---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/template_apis/podtemplate-v1
source: sources/en-documentation-openshift_container_platform-417-html-template_apis-podtemplate.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:08



## Overview
This page is the API reference for the **PodTemplate [v1]** resource in OpenShift Container Platform 4.17. A PodTemplate describes a template for creating copies of a predefined pod, encapsulating the full PodSpec specification. This is a core Kubernetes API object used internally by higher-level controllers (Deployments, ReplicaSets, Jobs) to define the pod structure they manage.

## Key Concepts
- **PodTemplate** is a v1 core API object (type `object`) that wraps a `PodTemplateSpec` containing pod metadata and a full `PodSpec`
- **PodSpec** is the heart of the template — the `containers` field is the only **required** field
- **Container types**: regular `containers` (required, at least one), `initContainers` (run sequentially before main containers), and `ephemeralContainers` (added to running pods for debugging, cannot be specified at creation)
- **DNS Policy** defaults to `ClusterFirst`; valid values: `ClusterFirst`, `ClusterFirstWithHostNet`, `Default`, `None`
- **Restart Policy** options: `Always` (default), `OnFailure`, `Never`
- **Affinity scheduling** has three types: `nodeAffinity`, `podAffinity`, `podAntiAffinity`
- Node affinity has two modes: `requiredDuringSchedulingIgnoredDuringExecution` (hard rule, terms are ORed) and `preferredDuringSchedulingIgnoredDuringExecution` (soft rule with weights 1-100)
- **Node selector operators**: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`
- **terminationGracePeriodSeconds** defaults to 30 seconds
- **Preemption policy**: `PreemptLowerPriority` (default) or `Never`
- **Priority keywords**: `system-node-critical` (highest) and `system-cluster-critical`
- **hostNetwork**, **hostPID**, **hostIPC** all default to `false`; **hostUsers** defaults to `true`
- **automountServiceAccountToken** controls automatic mounting of SA tokens
- **serviceAccount** is deprecated — use **serviceAccountName** instead
- **topologySpreadConstraints** are ANDed together
- **schedulingGates** block scheduling; can only be set at creation and removed afterward
- **resourceClaims** (alpha) requires the `DynamicResourceAllocation` feature gate

## Commands and Syntax
No CLI commands on this page — it is purely an API reference. Key structural paths:

```yaml
apiVersion: v1
kind: PodTemplate
metadata: { ... }
template:
  metadata: { ... }
  spec:
    containers:          # REQUIRED - at least one
    - name: myapp
      image: myimage
    initContainers: []   # optional, run before containers
    ephemeralContainers: [] # cannot be set at creation
    restartPolicy: Always
    dnsPolicy: ClusterFirst
    serviceAccountName: my-sa
    nodeSelector: {}
    affinity:
      nodeAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          nodeSelectorTerms:    # terms are ORed
          - matchExpressions:   # expressions are ANDed
            - key: disktype
              operator: In
              values: ["ssd"]
        preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 50
          preference:
            matchExpressions:
            - key: zone
              operator: In
              values: ["us-east-1a"]
    tolerations: []
    volumes: []
    securityContext: {}
    terminationGracePeriodSeconds: 30
```

## Relationships
- **Deployments, ReplicaSets, StatefulSets, Jobs, DaemonSets** all embed a PodTemplateSpec to define their pod structure
- **SecurityContext** (pod-level) relates to container-level securityContext; container values take precedence
- **ServiceAccount** ties to RBAC and pod identity
- **PriorityClass** objects define custom priority levels referenced by `priorityClassName`
- **RuntimeClass** controls the container runtime used (e.g., kata containers)
- **Volumes** connect to PersistentVolumeClaims, ConfigMaps, Secrets
- **Tolerations** pair with **Taints** on nodes for scheduling control
- **TopologySpreadConstraints** work with node labels/topology domains

## Exam-Relevant Points
- `containers` is the **only required field** in PodSpec — there must be at least one
- Default DNS policy is `ClusterFirst`; to use DNS with `hostNetwork: true`, you must explicitly set `ClusterFirstWithHostNet`
- Node affinity `requiredDuring...` terms are **ORed**; within each term, match expressions are **ANDed**
- `preferredDuring...` uses **weights** (1-100) to rank preference
- Node selector operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt` — know which require values arrays
- `serviceAccount` is **deprecated** — always use `serviceAccountName`
- Default `terminationGracePeriodSeconds` is **30**
- `restartPolicy` defaults to `Always`; Jobs typically use `OnFailure` or `Never`
- Init containers run **sequentially in order** before main containers; if any fails, the pod fails
- Ephemeral containers are added via the **ephemeralcontainers subresource**, not at pod creation
- `hostPID` and `shareProcessNamespace` **cannot both be set**
- `topologySpreadConstraints` are **ANDed** (all must be satisfied)
- `schedulingGates` can only be set at creation and removed afterward — they block scheduling

