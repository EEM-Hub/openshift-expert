---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:30

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Workloads APIs reference guide. It serves as an index to the detailed API object specifications for all workload-related resources in OpenShift. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- **Workloads APIs** are the Kubernetes and OpenShift API objects used to define, manage, and run containerized applications on a cluster.
- Core workload API objects include: Pod, Deployment, DeploymentConfig (OpenShift-specific, deprecated in 4.14+), ReplicaSet, StatefulSet, DaemonSet, Job, CronJob, ReplicationController.
- OpenShift extends upstream Kubernetes workload APIs with additional objects like **DeploymentConfig** and **BuildConfig**.
- This is a *reference guide* — it documents the API spec (fields, types, defaults) rather than usage patterns.

## Commands and Syntax
No commands are provided on this index page. Workloads API objects are typically managed via:
```bash
oc get <resource>          # List workload resources
oc describe <resource>     # Inspect workload API objects
oc api-resources           # List all available API resources including workloads
oc explain <resource>      # View API field documentation from the CLI
```

## Relationships
- **Pods** are the fundamental unit; all other workload controllers (Deployments, StatefulSets, DaemonSets, Jobs) create and manage Pods.
- Workloads APIs interact with **Networking APIs** (Services, Routes) for exposure, **Storage APIs** (PVCs) for persistence, and **Security APIs** (SCCs, ServiceAccounts) for access control.
- **BuildConfigs** (Builds API) produce container images that workload objects consume.
- **Operators** often manage workloads through higher-level custom resources.

## Exam-Relevant Points
- Know the distinction between Kubernetes-native workload types (Deployment, StatefulSet, DaemonSet, Job, CronJob) and OpenShift-specific types (DeploymentConfig, BuildConfig).
- **DeploymentConfig** is OpenShift-specific and deprecated in favor of Kubernetes **Deployments** starting in OCP 4.14.
- Understand which workload type to use for which scenario: StatefulSet for stateful apps, DaemonSet for per-node agents, Job/CronJob for batch work, Deployment for stateless apps.
- `oc explain` can be used to explore API object specs directly from the CLI — useful for discovering fields without documentation.

