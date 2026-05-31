---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis/schedule-and-quota-apis
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis-s.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:43

## Overview
This page provides a reference index of the Schedule and Quota APIs available in OpenShift Container Platform 4.17. These APIs govern resource consumption limits, request prioritization, and flow control at both namespace and cluster scope.

## Key Concepts
- **AppliedClusterResourceQuota** (`quota.openshift.io/v1`): A project-scoped mirror of ClusterResourceQuota. Lets project admins see which cluster-level quotas apply to their project and current usage. Compatibility level 1 (stable).
- **ClusterResourceQuota** (`quota.openshift.io/v1`): Enforces resource quotas across the entire cluster (not just a single namespace). Convertible to synthetic ResourceQuota objects for quota evaluation reuse. Compatibility level 1.
- **FlowSchema** (`flowcontrol.apiserver.k8s.io/v1`): Defines how inbound API requests are grouped into "flows" for API priority and fairness. Identified by FlowSchema name + flow distinguisher.
- **LimitRange** (`v1`): Sets per-resource-kind usage limits (default, min, max) within a single namespace.
- **PriorityClass** (`scheduling.k8s.io/v1`): Maps a priority class name to an integer value, used for pod scheduling priority.
- **PriorityLevelConfiguration** (`flowcontrol.apiserver.k8s.io/v1`): Configures a priority level used by the API Priority and Fairness system.
- **ResourceQuota** (`v1`): Enforces aggregate resource consumption limits per namespace.

## Commands and Syntax
This page is an API reference index; no CLI commands are shown. The relevant API groups are:
- `quota.openshift.io/v1` — OpenShift-specific quota APIs
- `flowcontrol.apiserver.k8s.io/v1` — Kubernetes API flow control
- `scheduling.k8s.io/v1` — Kubernetes scheduling priority
- `v1` (core) — LimitRange, ResourceQuota

## Relationships
- **ResourceQuota vs ClusterResourceQuota**: ResourceQuota is namespace-scoped (core K8s); ClusterResourceQuota is cluster-scoped (OpenShift extension).
- **AppliedClusterResourceQuota** is the read-only projection of ClusterResourceQuota into a specific project — it bridges cluster-admin quota policy and project-admin visibility.
- **FlowSchema + PriorityLevelConfiguration** work together as the API Priority and Fairness (APF) system to protect the API server from overload.
- **PriorityClass** relates to pod scheduling (not API flow control) — it determines pod preemption and scheduling order.
- **LimitRange** complements ResourceQuota: LimitRange sets per-pod/container defaults and limits; ResourceQuota sets aggregate totals.

## Exam-Relevant Points
- Know the difference between **ResourceQuota** (namespace-scoped, core K8s) and **ClusterResourceQuota** (cluster-scoped, OpenShift-specific).
- **AppliedClusterResourceQuota** is how project admins view cluster-level quotas affecting their project — they cannot modify the quota, only observe it.
- **LimitRange** operates per resource kind within a namespace (e.g., default CPU/memory for containers), while **ResourceQuota** caps the total across all pods in the namespace.
- **PriorityClass** values are integers — higher values mean higher priority for scheduling and preemption.
- **FlowSchema** and **PriorityLevelConfiguration** are part of the API Priority and Fairness feature, which replaced max-in-flight request handling for the API server.
- The `quota.openshift.io/v1` API group is OpenShift-specific; the others are upstream Kubernetes APIs.

