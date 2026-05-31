---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/schedule_and_quota_apis
source: sources/en-documentation-openshift_container_platform-421-html-schedule_and_quota_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:56

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Schedule and Quota API reference. It serves as an index to the API objects that control workload scheduling and resource quota enforcement in an OpenShift cluster. The page itself contains no substantive technical content — it links to detailed specifications for individual API objects.

## Key Concepts
- **Schedule and Quota APIs** are a category of OpenShift API objects that govern how workloads are placed on nodes and how resource consumption is limited.
- This API group typically includes objects such as:
  - **ResourceQuota** — limits aggregate resource consumption per namespace
  - **LimitRange** — sets default and min/max constraints on individual pods/containers
  - **PriorityClass** — assigns scheduling priority to pods
  - **Scheduler** (config) — controls the behavior of the kube-scheduler
  - **AppliedClusterResourceQuota** — cluster-scoped quotas applied across multiple namespaces
- These APIs are documented as part of the OCP 4.21 API reference (versioned alongside the platform).

## Commands and Syntax
No commands or configuration syntax are present on this landing page. The detailed child pages would contain the full API object specs (fields, types, defaults).

## Relationships
- **Nodes and scheduling**: Schedule APIs interact with node selectors, taints/tolerations, and affinity rules.
- **Namespace administration**: Quotas and limit ranges are fundamental to multi-tenant namespace governance.
- **Cluster administration**: ClusterResourceQuotas allow platform admins to enforce limits across project boundaries.
- **Workload APIs**: Pods, Deployments, and other workload objects are directly affected by scheduling and quota constraints.

## Exam-Relevant Points
- Know the difference between **ResourceQuota** (aggregate namespace limits) and **LimitRange** (per-pod/container defaults and bounds).
- **AppliedClusterResourceQuota** is an OpenShift-specific extension beyond upstream Kubernetes.
- Scheduling and quota APIs are in the "Schedule and quota" API group — distinct from workload, security, or network API groups.
- Understanding which API objects are OpenShift-specific vs. upstream Kubernetes is commonly tested.

