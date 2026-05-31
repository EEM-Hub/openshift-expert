---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/working-with-pods
source: sources/en-documentation-openshift_container_platform-417-html-nodes-working-with-pods.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:00

## Overview
This page covers the fundamentals of working with pods in OpenShift Container Platform 4.17, including pod definitions, resource requests and limits, viewing and monitoring pods, configuring pod behavior (restart policies, bandwidth limits, disruption budgets), and managing pod health and lifecycle.

## Key Concepts
- A **pod** is one or more containers deployed together on one host — the smallest compute unit that can be defined, deployed, and managed
- Each pod gets its own internal IP address, owning its entire port space; containers within a pod share local storage and networking
- Pods are **immutable** while running — changes require terminating and recreating the pod
- Pods are **expendable** and do not maintain state when recreated; they should be managed by higher-level controllers (Deployments, ReplicaSets, DaemonSets), not directly by users
- **Bare pods** not managed by a replication controller will NOT be rescheduled upon node disruption
- **CPU requests/limits**: Requests are minimum needed for scheduling; limits are enforced via CPU throttling (hard limit). Pods are NOT terminated for exceeding CPU limits
- **Memory requests/limits**: Limits enforced by kernel OOM kills — reactive enforcement, so a container can temporarily exceed its memory limit before being killed
- CPU unit: 1 CPU = 1 physical/virtual core; fractional allowed (e.g., `0.5`, `100m` = 100 millicores)
- Minimum CPU allocation per pod: **10 mCPU** (even if less is requested)
- Memory suffixes: `E`, `P`, `T`, `G`, `M`, `k` (decimal) or `Ei`, `Pi`, `Ti`, `Gi`, `Mi`, `Ki` (binary)
- **Pod Disruption Budget (PDB)**: Specifies minimum number/percentage of replicas that must remain available during voluntary disruptions (not node failures)
  - `minAvailable`: minimum pods that must be running
  - `maxUnavailable`: maximum pods allowed to be down
  - Default `maxUnavailable` for machine config pools is **1** — do not change to 3 for control plane
- **Restart policies**: `Always` (default), `OnFailure`, `Never` — exponential back-off delay (10s, 20s, 40s) capped at 5 minutes
- After a pod is bound to a node, it will **never** be rebound to another node
- **Bandwidth limiting**: Uses annotations `kubernetes.io/ingress-bandwidth` and `kubernetes.io/egress-bandwidth`; egress uses policing (drops packets), ingress uses shaping (queues packets)

## Commands and Syntax

```bash
# Switch project
oc project <project_name>

# List pods
oc get pods
oc get pods -o wide    # includes IP and node

# View pod resource usage (requires cluster-reader + metrics)
oc adm top pods -n <namespace>
oc adm top pod --selector='<label>'

# View logs
oc logs -f <pod_name> -c <container_name>
oc logs <object_type>/<resource_name>    # e.g., oc logs deployment/ruby

# Check PDBs across all namespaces
oc get poddisruptionbudget --all-namespaces

# Create a resource from file
oc create -f <file_or_dir_path>
```

**Pod YAML example (key elements):**
```yaml
kind: Pod
apiVersion: v1
metadata:
  name: example
  labels:
    app: abc
spec:
  restartPolicy: Always
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: abc
      image: registry.access.redhat.com/ubi7/ubi-init:latest
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      resources:
        limits:
          memory: "100Mi"
          cpu: "1"
        requests:
          memory: "100Mi"
          cpu: "1"
      volumeMounts:
        - name: cache-volume
          mountPath: /cache
  volumes:
    - name: cache-volume
      emptyDir:
        sizeLimit: 500Mi
```

**PodDisruptionBudget example:**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      name: my-pod
```

**Bandwidth limiting annotations:**
```json
"annotations": {
    "kubernetes.io/ingress-bandwidth": "10M",
    "kubernetes.io/egress-bandwidth": "10M"
}
```

## Relationships
- **Controllers** (Deployments, ReplicaSets, DaemonSets, Jobs) manage pod lifecycle — pods should not be created directly
- **Persistent Volumes** attach to pods; high file-count PVs can cause pod startup delays
- **Nodes** — pods are scheduled to nodes based on resource requests; once bound, never rebound
- **Security Context Constraints (SCCs)** control what pods can do (privileged containers, user selection)
- **Huge Pages** — Linux-specific memory feature configurable at pod level
- **Priority and Preemption** — lower-priority pods may be evicted despite PDB constraints
- **Metrics** must be installed to use `oc adm top pods`
- **cgroups** — kernel mechanism that enforces CPU/memory limits on Linux nodes

## Exam-Relevant Points
- Pods are immutable and expendable — changes require recreation
- Bare pods are NOT rescheduled on node failure (must use a controller)
- Default restart policy is `Always`; back-off delay caps at 5 minutes
- CPU limits = throttling (not termination); Memory limits = OOM kill (reactive)
- `100m` = 0.1 CPU = 100 millicores; minimum allocatable = 10 mCPU
- `oc get pods -o wide` shows pod IP and node placement
- `oc adm top pods` requires `cluster-reader` permission AND metrics installed
- `oc logs -f` follows logs; `-c` specifies container in multi-container pods
- PDB `minAvailable` of 100% or `maxUnavailable` of 0 can block node drains
- Default `maxUnavailable` is 1 for all machine config pools — do not set to 3 for control plane
- PDBs only honored on **voluntary** evictions, not node failures
- Do not mount volumes to container root `/` — risk of host corruption
- Bandwidth annotations: `kubernetes.io/ingress-bandwidth`, `kubernetes.io/egress-bandwidth`
- Restart policy mapping: Jobs → `OnFailure`/`Never`; RC/Deployments → `Always`; DaemonSets → Any

