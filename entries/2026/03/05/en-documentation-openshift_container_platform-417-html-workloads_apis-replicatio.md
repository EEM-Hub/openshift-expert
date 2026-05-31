---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/replicationcontroller-v1
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-replicatio.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:33

## Overview

This page documents the **ReplicationController [v1]** API resource in OpenShift Container Platform 4.17. A ReplicationController ensures a specified number of pod replicas are running at any given time. The page provides the full API specification including the object structure, pod template spec, affinity/anti-affinity rules, container specs, volume definitions, security contexts, and status fields.

## Key Concepts

- **ReplicationController** is a core v1 Kubernetes resource that maintains a desired number of pod replicas
- `spec.replicas` defaults to **1**; distinguishes between explicit zero and unspecified
- `spec.selector` is a label query matching pods to manage; if empty, defaults to labels on the pod template
- `spec.minReadySeconds` controls how long a new pod must be ready (no crashes) before considered available (default: 0)
- If ReplicationController labels are empty, they default to match the managed pod labels
- The pod template (`spec.template`) defines the pod spec including containers, volumes, scheduling, and security
- `containers` is the only **required** field in PodSpec — at least one container must exist
- **Init containers** run sequentially before app containers; if any fails, the pod fails per its `restartPolicy`
- **Ephemeral containers** are temporary debugging containers added to running pods via the `ephemeralcontainers` subresource — cannot be specified at creation time
- `restartPolicy` values: **Always** (default), **OnFailure**, **Never**
- `terminationGracePeriodSeconds` defaults to **30 seconds**
- DNS policies: **ClusterFirst** (default), **ClusterFirstWithHostNet**, **Default**, **None**
- `preemptionPolicy`: **PreemptLowerPriority** (default) or **Never**
- Special priority class names: `system-node-critical` (highest) and `system-cluster-critical`
- Status tracks: `replicas`, `readyReplicas`, `availableReplicas`, `fullyLabeledReplicas`, `observedGeneration`, and `conditions`

## Commands and Syntax

No CLI commands on this page — it is an API reference. Key structural paths:

```yaml
apiVersion: v1
kind: ReplicationController
metadata: { ... }
spec:
  replicas: 3
  selector:
    app: myapp
  minReadySeconds: 10
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: mycontainer
          image: myimage
      restartPolicy: Always
      terminationGracePeriodSeconds: 30
      serviceAccountName: my-sa
      nodeSelector: { key: value }
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: label-key
                    operator: In    # In, NotIn, Exists, DoesNotExist, Gt, Lt
                    values: [value1]
        podAffinity: { ... }
        podAntiAffinity: { ... }
```

## Relationships

- **ReplicationController vs ReplicaSet/Deployment**: ReplicationController is the older mechanism; Deployments with ReplicaSets are the modern replacement, supporting rolling updates and rollbacks
- **DeploymentConfig** (OpenShift-specific, now deprecated) used ReplicationControllers internally
- Deeply connected to **PodSpec** — the template spec is shared with Deployments, DaemonSets, StatefulSets, Jobs
- Affinity rules tie into **node labels**, **topology domains**, and **pod scheduling**
- References **ServiceAccounts**, **Secrets** (imagePullSecrets), **PriorityClasses**, **RuntimeClasses**, **ResourceClaims**, and **Volumes**
- Status conditions follow the standard Kubernetes condition pattern (type, status, reason, message, lastTransitionTime)

## Exam-Relevant Points

- ReplicationController is a **v1 core API** resource (not apps/v1 like ReplicaSet)
- `selector` in ReplicationController uses **equality-based** label selectors only (unlike ReplicaSet which supports set-based)
- Default `replicas` is **1**, default `restartPolicy` is **Always**, default `terminationGracePeriodSeconds` is **30**
- Default DNS policy is **ClusterFirst**; use **ClusterFirstWithHostNet** when `hostNetwork: true`
- Node affinity operators: **In, NotIn, Exists, DoesNotExist, Gt, Lt**
- `requiredDuringScheduling` = hard constraint; `preferredDuringScheduling` = soft constraint (with weights 1-100)
- Node selector terms are **ORed**; match expressions within a term are **ANDed**
- ReplicationControllers are largely superseded by **Deployments** in modern OpenShift/Kubernetes — know the distinction
- `minReadySeconds` determines when a pod counts as "available" vs merely "ready"

