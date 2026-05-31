---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/schedule_and_quota_apis
source: sources/en-documentation-openshift_container_platform-417-html-schedule_and_quota_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:44

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Schedule and Quota API reference. It serves as an index to the API objects that control workload scheduling and resource quota management. The page itself contains no substantive technical content — it points to detailed specifications for each API object.

## Key Concepts
- **Schedule and Quota APIs** are a category of OpenShift API objects that govern how workloads are placed on nodes and how resource consumption is constrained.
- This API group typically includes objects such as:
  - **AppliedClusterResourceQuota** — cluster-scoped quotas applied to namespaces
  - **ClusterResourceQuota** — defines resource quotas across multiple namespaces
  - **ResourceQuota** (from Kubernetes) — limits aggregate resource consumption per namespace
  - **LimitRange** (from Kubernetes) — sets default/min/max resource constraints per pod/container
  - **PriorityClass** — defines scheduling priority for pods
  - **Scheduler** — configures the cluster scheduler behavior

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. Individual API object pages would contain `oc` CLI examples and YAML specifications.

## Relationships
- **Connects to Cluster Administration**: Quotas enforce governance policies across namespaces and clusters.
- **Connects to Scheduling**: PriorityClass and Scheduler configs determine pod placement and preemption behavior.
- **Connects to Multi-tenancy**: ClusterResourceQuota and AppliedClusterResourceQuota enable fair resource sharing across projects/tenants.
- **Connects to Kubernetes core APIs**: ResourceQuota and LimitRange are Kubernetes-native objects; OpenShift extends them with cluster-scoped variants.

## Exam-Relevant Points
- Know the difference between **ResourceQuota** (namespace-scoped) and **ClusterResourceQuota** (spans multiple namespaces via label/annotation selectors).
- **LimitRange** sets per-pod/container defaults and limits; **ResourceQuota** sets aggregate namespace limits — they complement each other.
- Schedule and quota APIs are in the same category because both control **where** and **how much** workloads can run.
- This content applies to OpenShift 4.17 but the concepts are stable across 4.x versions.

