---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/quotas
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-quo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:36

## Overview
Resource quotas in OpenShift Container Platform constrain aggregate resource consumption per project. Defined by `ResourceQuota` objects, they limit both the quantity of objects (pods, services, secrets, etc.) and the total compute resources (CPU, memory, storage) that can be consumed within a project. Cluster administrators set quotas per project, and the system enforces them by denying requests that would exceed limits.

## Key Concepts
- **ResourceQuota** is a `kind: ResourceQuota` (apiVersion: v1) object that sets hard limits on resource usage per project
- A pod is **non-terminal** unless `status.phase` is `Failed` or `Succeeded` — quotas on compute resources only count non-terminal pods
- `cpu` and `requests.cpu` are interchangeable; same for `memory`/`requests.memory` and `ephemeral-storage`/`requests.ephemeral-storage`
- **Quota scopes** restrict which pods a quota applies to:
  - `BestEffort` — pods with no requests/limits for cpu or memory; can only limit `pods`
  - `NotBestEffort` — pods that have requests/limits; can track pods, cpu, memory, and their requests/limits
  - `Terminating` — pods where `spec.activeDeadlineSeconds >= 0` (e.g., build/deployer pods)
  - `NotTerminating` — pods where `spec.activeDeadlineSeconds` is nil (long-running pods like web servers)
- **Enforcement behavior**: after quota creation, new resource creation is blocked until usage statistics are calculated; quota usage is incremented immediately on create/modify but decremented asynchronously on delete
- If a quota specifies `requests.cpu` or `requests.memory`, every incoming container **must** explicitly specify those requests
- If a quota specifies `limits.cpu` or `limits.memory`, every incoming container **must** explicitly specify those limits
- **Extended resources** (e.g., GPUs) do not allow overcommitment — only `requests.` prefix is supported for quota items
- Per-storage-class quotas use the format `<storage-class-name>.storageclass.storage.k8s.io/requests.storage`
- Setting a storage class quota to `"0"` effectively prevents any use of that storage class
- **Object count quotas** use the `count/<resource>.<group>` syntax for any standard namespaced resource
- **ClusterResourceQuota** applies quotas across multiple projects using label or annotation selectors
- A ClusterResourceQuota distributes its budget across matched projects; it does not guarantee equal distribution per project
- **LimitRange** is different from ResourceQuota — LimitRanges set per-pod/container defaults and constraints, while ResourceQuota sets aggregate project-wide limits

## Commands and Syntax

```bash
# Create a quota from a file
oc create -f <file> [-n <project_name>]

# Create object count quota from CLI
oc create quota <name> \
    --hard=count/<resource>.<group>=<quota>,count/<resource>.<group>=<quota>

# Example: limit deployments, replicasets, pods, secrets
oc create quota test \
    --hard=count/deployments.apps=2,count/replicasets.apps=4,count/pods=3,count/secrets=4

# List quotas in a project
oc get quota -n <project_name>

# Describe a specific quota
oc describe quota <quota_name> -n <project_name>

# Delete a quota
oc delete resourcequota <quota_name>

# View applied cluster quotas for a project
oc describe AppliedClusterResourceQuota

# Create a ClusterResourceQuota by annotation
oc create clusterresourcequota for-user \
    --project-annotation-selector openshift.io/requester=<user_name> \
    --hard pods=10 --hard secrets=20

# Create a ClusterResourceQuota by label
oc create clusterresourcequota for-name \
    --project-label-selector=name=frontend \
    --hard=pods=10 --hard=secrets=20

# List cluster quotas
oc get clusterresourcequota
oc describe clusterresourcequota <name>
```

**Sample ResourceQuota YAML (compute)**:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-resources
spec:
  hard:
    pods: "4"
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
```

**Sample with scope**:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-resources-long-running
spec:
  hard:
    pods: "4"
    limits.cpu: "4"
    limits.memory: "2Gi"
  scopes:
  - NotTerminating
```

**ClusterResourceQuota**:
```yaml
apiVersion: quota.openshift.io/v1
kind: ClusterResourceQuota
metadata:
  name: for-user
spec:
  quota:
    hard:
      pods: "10"
      secrets: "20"
  selector:
    annotations:
      openshift.io/requester: <user_name>
```

## Relationships
- **LimitRange** complements ResourceQuota — LimitRanges set per-container/pod defaults and min/max, while ResourceQuota enforces project-wide aggregate totals
- **Projects/Namespaces** — quotas are scoped per project; ClusterResourceQuota spans multiple projects
- **Persistent Volumes and Storage Classes** — quotas can restrict PVC count and storage requests per storage class
- **Build and Deploy pods** — the `Terminating`/`NotTerminating` scopes distinguish between short-lived build/deployer pods and long-running application pods
- **Quality of Service (QoS)** — `BestEffort` and `NotBestEffort` scopes tie into Kubernetes QoS classes
- **RBAC** — cluster admins create quotas; `AppliedClusterResourceQuota` allows developers to view quotas applied to their projects
- **Extended resources** (GPUs via device plugins) can be quota-controlled using `requests.<vendor>/<resource>` syntax

## Exam-Relevant Points
- `cpu` and `requests.cpu` are **interchangeable** — same for memory and ephemeral-storage equivalents
- When a quota specifies `requests.cpu` or `limits.memory`, containers **must** explicitly declare those values or creation is rejected
- Quota usage is incremented **immediately** on creation but decremented **asynchronously** on deletion
- `BestEffort` scope can **only** restrict `pods` count
- `NotTerminating` matches pods where `spec.activeDeadlineSeconds` is nil; `Terminating` matches pods where it is `>= 0`
- Object count quotas use `count/<resource>.<group>` syntax (e.g., `count/deployments.apps`)
- Setting a storage class quota value to `"0"` **prevents** any use of that storage class
- Extended resources (GPUs) only support `requests.` prefix — overcommitment is not allowed
- `ClusterResourceQuota` can select projects by **annotation** (`openshift.io/requester`) or by **label**; it cannot use both simultaneously
- ClusterResourceQuota is **not guaranteed to distribute evenly** — one project could consume the entire cluster quota budget
- `oc describe quota` shows Used vs Hard columns for each resource
- The `openshift.io/imagestreams` resource name controls image stream count per project

