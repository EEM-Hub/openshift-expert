---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:42

## Overview
This is the landing page for the Schedule and Quota APIs reference in OpenShift Container Platform 4.17. It serves as an index to the API objects related to scheduling workloads and managing resource quotas. The page itself contains no detailed content — it points to sub-pages covering individual API objects.

## Key Concepts
- **Schedule and Quota APIs** are a category of OpenShift API objects that control how workloads are placed on nodes (scheduling) and how resource consumption is limited (quotas).
- This API group typically includes objects such as:
  - `ResourceQuota` — limits aggregate resource consumption per namespace
  - `LimitRange` — sets default and min/max resource constraints per pod/container
  - `PriorityClass` — defines scheduling priority for pods
  - `Scheduler` / `Scheduler` profile configuration
  - `ClusterResourceQuota` — OpenShift-specific quota applied across multiple namespaces
  - `AppliedClusterResourceQuota` — shows which cluster-level quotas apply to a given namespace

## Commands and Syntax
No commands or configuration syntax are provided on this index page. Individual API object pages would contain spec/status field definitions and example YAML.

## Relationships
- Connects to **Nodes and scheduling** — scheduling APIs determine pod placement via taints, tolerations, affinities, and priority classes.
- Connects to **Resource management** — quotas and limit ranges enforce capacity constraints at the namespace level.
- Connects to **Multi-tenancy** — `ClusterResourceQuota` is key for multi-tenant clusters where admins need cross-namespace resource limits.
- Connects to **RBAC and administration** — managing quotas requires appropriate cluster or namespace admin permissions.

## Exam-Relevant Points
- Know the difference between `ResourceQuota` (namespace-scoped aggregate limits) and `LimitRange` (per-pod/container defaults and bounds).
- `ClusterResourceQuota` is an OpenShift-specific extension not found in upstream Kubernetes — it applies quotas across namespaces using label or annotation selectors.
- `PriorityClass` affects both scheduling order and preemption behavior.
- Quotas can limit compute resources (CPU, memory), object counts (pods, services, configmaps), and storage requests.
- A pod that exceeds a `LimitRange` will be rejected at admission time; a namespace that would exceed its `ResourceQuota` will have new resource creation blocked.

