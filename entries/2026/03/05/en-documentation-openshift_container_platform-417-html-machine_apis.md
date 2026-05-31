---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:04

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Machine API reference guide. It serves as an index to the detailed specifications of machine API objects used to manage compute resources in an OpenShift cluster. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- **Machine API** — a set of Kubernetes custom resources that manage the lifecycle of compute machines (nodes) in an OpenShift cluster
- The Machine API is a core part of OpenShift's infrastructure automation layer
- Machine API objects include resources like `Machine`, `MachineSet`, `MachineHealthCheck`, `MachineAutoscaler`, and `ClusterAutoscaler`
- This is a **reference guide** (API specs), distinct from the procedural/conceptual docs on machine management

## Commands and Syntax
No commands or syntax are provided on this index page. The underlying reference documents would contain API object field specifications (GVK, spec, status fields).

## Relationships
- **Machine Management** — the Machine API objects are what the machine management workflows (scaling, health checks, autoscaling) operate on
- **Infrastructure providers** — Machine API implementations are provider-specific (AWS, Azure, GCP, vSphere, bare metal, etc.)
- **Cluster Operators** — the `machine-api` cluster operator manages these controllers
- **Nodes** — Machines are the API representation that results in Kubernetes nodes being provisioned

## Exam-Relevant Points
- The Machine API is the declarative interface for managing cluster compute infrastructure
- Key API objects to know: `Machine`, `MachineSet`, `MachineHealthCheck`, `MachineAutoscaler`, `ClusterAutoscaler`
- The Machine API is available on OCP 4.x (not on standalone Kubernetes without additional operators)
- Understanding the distinction between the Machine API (infrastructure-level) and Nodes (Kubernetes-level) is fundamental

