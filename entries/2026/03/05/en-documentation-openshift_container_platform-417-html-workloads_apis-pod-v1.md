---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/pod-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-pod-v1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:32

## Overview
This page documents the Pod v1 API resource in OpenShift Container Platform 4.17. A Pod is the smallest deployable unit in Kubernetes/OpenShift — a collection of one or more containers that are co-scheduled on the same host, share networking and storage, and are created by clients and scheduled onto nodes. The page exhaustively covers the PodSpec schema including containers, scheduling (affinity/anti-affinity, tolerations, topology spread), security contexts, DNS configuration, volumes, and status fields.

## Key Concepts

- **Pod** is a v1 core API resource (`kind: Pod`, `apiVersion: v1`) — the fundamental schedulable unit
- **PodSpec** (`.spec`) describes the desired state; the only **required** field is `containers` (at least one)
- **Container types**: regular containers, **init containers** (run sequentially before app containers), and **ephemeral containers** (added to running pods for debugging via the `ephemeralcontainers` subresource)
- **Init containers** run in order; if any fails, the pod fails; they cannot have lifecycle hooks or probes
- **Ephemeral containers** have no resource guarantees, are not restarted, and cannot be removed once added
- **Restart policies**: `Always` (default), `OnFailure`, `Never`
- **DNS policies**: `ClusterFirst` (default), `ClusterFirstWithHostNet`, `Default`, `None`; custom DNS via `dnsConfig`
- **Host namespaces**: `hostNetwork`, `hostPID`, `hostIPC`, `hostUsers` — each defaults to false except `hostUsers` (defaults to true)
- **`terminationGracePeriodSeconds`**: defaults to 30 seconds; the window between SIGTERM and SIGKILL
- **`activeDeadlineSeconds`**: maximum duration a pod may run before being marked failed
- **Service account**: set via `serviceAccountName`; `automountServiceAccountToken` controls token mounting
- **`imagePullSecrets`**: references to Secrets for pulling container images
- **Scheduling controls**:
  - `nodeSelector` — simple label-based node selection
  - `nodeName` — direct node assignment (bypasses scheduler)
  - `affinity` — complex rules (nodeAffinity, podAffinity, podAntiAffinity)
  - `tolerations` — allow scheduling on tainted nodes
  - `topologySpreadConstraints` — distribute pods across failure domains
  - `schedulingGates` — block scheduling until gates are removed
  - `schedulerName` — select an alternative scheduler
- **Priority and preemption**: `priority`, `priorityClassName`, `preemptionPolicy` (`PreemptLowerPriority` default, or `Never`)
- **Special priority classes**: `system-node-critical` and `system-cluster-critical` (highest priorities)
- **Readiness gates**: additional conditions beyond container readiness that must be true for pod readiness
- **`shareProcessNamespace`**: enables cross-container process visibility; cannot be combined with `hostPID`
- **Pod hostname**: controlled by `hostname` and `subdomain`; FQDN pattern is `<hostname>.<subdomain>.<namespace>.svc.<cluster-domain>`
- **`overhead`**: resource overhead for RuntimeClass; auto-set by the RuntimeClass admission controller
- **Affinity operators** for node selectors: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`
- **Affinity terms**: `required` = hard constraint (must match); `preferred` = soft constraint (weighted, best-effort)
- **Node selector terms are ORed**; match expressions within a term are **ANDed**

## Commands and Syntax

```yaml
# Minimal Pod definition
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: app
    image: registry.example.com/app:latest

# Node affinity example
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:          # terms are ORed
        - matchExpressions:         # expressions are ANDed
          - key: topology.kubernetes.io/zone
            operator: In
            values: ["us-east-1a"]
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 50
        preference:
          matchExpressions:
          - key: node-type
            operator: In
            values: ["high-memory"]

# Simple node selector
spec:
  nodeSelector:
    disktype: ssd

# DNS configuration
spec:
  dnsPolicy: None
  dnsConfig:
    nameservers: ["8.8.8.8"]
    searches: ["example.com"]

# Tolerations
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"

# Host networking
spec:
  hostNetwork: true
  dnsPolicy: ClusterFirstWithHostNet   # required with hostNetwork
```

## Relationships

- **Deployments / ReplicaSets / DaemonSets / StatefulSets / Jobs** — higher-level controllers that manage Pod lifecycle
- **ServiceAccount** — identity and RBAC binding for the pod
- **Secrets** — referenced via `imagePullSecrets` for registry auth
- **PriorityClass** — referenced by `priorityClassName` for scheduling priority
- **RuntimeClass** — referenced by `runtimeClassName`; sets pod `overhead` automatically
- **Node / Taints / Labels** — targeted by `nodeSelector`, `affinity`, `tolerations`
- **PodSecurityContext** — pod-level security settings (overlaps with container-level `securityContext`)
- **Volumes / PersistentVolumeClaims** — storage attached at the pod level, mounted into containers
- **TopologySpreadConstraints** — interact with node topology labels for HA distribution
- **ResourceClaims (DynamicResourceAllocation)** — alpha feature for dynamic device/resource allocation

## Exam-Relevant Points

- A Pod **must** have at least one container in `.spec.containers`; this is the only required PodSpec field
- Default `restartPolicy` is **Always**; default `dnsPolicy` is **ClusterFirst**
- Default `terminationGracePeriodSeconds` is **30**
- When using `hostNetwork: true`, you **must** set `dnsPolicy: ClusterFirstWithHostNet` to retain cluster DNS
- `nodeName` bypasses the scheduler entirely; `nodeSelector` uses label matching through the scheduler
- Node affinity `requiredDuringScheduling` = hard rule; `preferredDuringScheduling` = soft/weighted rule
- Node selector terms are **ORed**; match expressions within a term are **ANDed**
- Valid node selector operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`
- Init containers run **sequentially** and must all succeed; they **cannot** have probes or lifecycle hooks
- Ephemeral containers are added via the **ephemeralcontainers subresource**, not by updating the pod spec
- `shareProcessNamespace` and `hostPID` are **mutually exclusive**
- `system-node-critical` has **higher** priority than `system-cluster-critical`
- Preemption can be disabled per-pod with `preemptionPolicy: Never`
- `schedulingGates` can only be set at creation and removed afterward (not added post-creation)
- `enableServiceLinks` defaults to **true** (injects service info as env vars)
- `automountServiceAccountToken` can be set to **false** to prevent automatic token mounting

