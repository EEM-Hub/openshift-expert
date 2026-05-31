---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/workloads_apis
source: sources/en-documentation-openshift_container_platform-417-html-workloads_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:34

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Workloads APIs reference guide. It serves as an index to the detailed specifications of all workloads-related API objects. The page itself contains no substantive technical content beyond identifying the scope of the reference.

## Key Concepts
- **Workloads APIs** are the set of Kubernetes/OpenShift API objects that define and manage application workloads running on the cluster.
- This is a **reference guide**, meaning it documents API object schemas and specifications rather than procedures or tutorials.
- Covers OpenShift Container Platform **4.17** specifically.

## Commands and Syntax
None provided on this page — it is a navigational index to the full API reference documentation.

## Relationships
- Falls under the broader **OpenShift Container Platform documentation** hierarchy.
- Workloads APIs include objects like Deployments, DeploymentConfigs, StatefulSets, DaemonSets, Jobs, CronJobs, Pods, ReplicaSets, ReplicationControllers, and OpenShift-specific resources like BuildConfigs and Builds.
- Related API groups include **Networking APIs**, **Storage APIs**, **Security APIs**, and **Config APIs**.

## Exam-Relevant Points
- Know that OpenShift exposes **workloads APIs** as a distinct API category — understanding the boundary between workloads, networking, and storage APIs helps when navigating the platform.
- The workloads API group is where you find the core objects for running applications (Pods, Deployments, Jobs, etc.).
- OpenShift 4.x uses standard Kubernetes workload APIs plus OpenShift-specific extensions (e.g., DeploymentConfig, BuildConfig).

