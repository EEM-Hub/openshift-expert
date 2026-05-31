---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/storage/understanding-ephemeral-storage
source: sources/en-documentation-openshift_container_platform-417-html-storage-understanding-eph.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:57

## Overview
Ephemeral storage in OpenShift Container Platform provides temporary, node-local storage for pods and containers that does not persist beyond the pod's lifecycle and cannot be shared across pods. It is used for scratch space, caching, and logs, and can be managed through resource requests, limits, and quotas to prevent node-level storage exhaustion and pod eviction.

## Key Concepts
- **Ephemeral storage** is transient local storage whose lifetime does not extend beyond the life of the individual pod
- It is **unstructured** and **shared** between all pods on a node, plus system processes, the container runtime, and OpenShift itself
- Pods **cannot detect** how much local storage is available, and **cannot request guaranteed** local storage — it is a **best-effort resource**
- Pods can be **evicted** if other pods fill local storage; new pods are not admitted until storage is reclaimed
- The ephemeral storage framework does **not** directly affect I/O throughput or latency
- Two partition types exist:
  - **Root partition**: holds `/var/lib/kubelet/` and `/var/log/`; consumed via EmptyDir volumes, container logs, image layers, and writable layers
  - **Runtime partition** (optional): used for overlay filesystems; if present, the root partition does not hold image layers or writable storage

## Commands and Syntax

**Setting requests and limits per container:**
```yaml
spec:
  containers:
  - name: app
    resources:
      requests:
        ephemeral-storage: "2Gi"
      limits:
        ephemeral-storage: "4Gi"
```

**Using an emptyDir volume for ephemeral storage:**
```yaml
volumes:
  - name: ephemeral
    emptyDir: {}
```

**Unit suffixes:** E, P, T, G, M, k (decimal) or Ei, Pi, Ti, Gi, Mi, Ki (binary). Case-sensitive — `400M` = 400 megabytes; `400m` = 0.4 bytes.

**Monitoring ephemeral storage:**
```bash
df -h /var/lib
```
Check `/var/lib/kubelet` and `/var/lib/containers` for consumption data.

## Relationships
- **Pod scheduling**: the scheduler checks that the sum of ephemeral storage requests fits within the node's allocatable ephemeral storage
- **Pod eviction**: kubelet evicts pods when container usage exceeds its limit or total pod usage exceeds the sum of all container limits
- **Resource quotas**: cluster admins can set per-project quotas covering ephemeral storage requests across all non-terminal pods
- **EmptyDir volumes**: a primary mechanism for consuming ephemeral storage; their usage counts toward pod-level limits
- **Persistent Volumes**: ephemeral storage is the counterpart — no persistence, no SLAs, no cross-pod sharing

## Exam-Relevant Points
- Pod-level ephemeral storage limit = **sum of all container limits** in the pod; pod-level request = sum of all container requests
- Suffixes are **case-sensitive**: `M` (megabytes) vs `Mi` (mebibytes) vs `m` (millibytes — almost certainly a mistake)
- Ephemeral storage is set via `spec.containers[].resources.requests.ephemeral-storage` and `spec.containers[].resources.limits.ephemeral-storage`
- The **root partition** default path is `/var/lib/kubelet/`
- Kubelet eviction occurs at **both** container level (individual limit exceeded) and pod level (total usage exceeds sum of limits)
- EmptyDir volume usage counts toward the **pod's** overall ephemeral storage consumption
- Monitor with `df -h /var/lib`; if `/var/lib/containers` is on a separate disk, only `/var/lib/kubelet` space is shown

