---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/workloads_apis
source: sources/en-documentation-openshift_container_platform-421-html-workloads_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:02

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Workloads APIs reference guide. It serves as an index to the detailed specifications of all workload-related API objects. The page itself contains no substantive technical content beyond identifying the scope of the reference.

## Key Concepts
- **Workloads APIs** are a category of API objects in OpenShift Container Platform that deal with running and managing application workloads (Pods, Deployments, DeploymentConfigs, Jobs, CronJobs, DaemonSets, StatefulSets, ReplicaSets, etc.)
- This is an **API reference** document — it describes object specifications, not tutorials or how-to guides
- Applies to OCP 4.21 (with versions available back to 3.x)

## Commands and Syntax
None provided on this page (it is an index page).

## Relationships
- Parent category of individual workload API object references (Pod, Deployment, DeploymentConfig, Job, CronJob, DaemonSet, StatefulSet, ReplicaSet, Build, BuildConfig, etc.)
- Relates to **Kubernetes workload controllers** — OpenShift extends the upstream Kubernetes workloads API group with additional objects like `DeploymentConfig` and `Build`
- Connects to **Builds APIs** and **Image APIs** which are often used alongside workload objects

## Exam-Relevant Points
- Know the distinction between **Workloads APIs** and other API categories (networking, security, storage, config)
- OpenShift workload APIs include both standard Kubernetes objects and OpenShift-specific extensions
- API documentation is versioned per OCP release — API objects and fields can change between versions

