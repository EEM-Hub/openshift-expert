---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/getting_started/kubernetes-overview
source: sources/en-documentation-openshift_container_platform-417-html-getting_started-kubernete.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:17

## Overview

This page introduces Kubernetes as the foundational technology underlying OpenShift Container Platform. It covers the evolution from traditional deployments to containerization, describes core Kubernetes components and resources, and explains how OpenShift Container Platform extends Kubernetes with enterprise-ready features.

## Key Concepts

- **Kubernetes** is an open source container orchestration tool developed by Google for running and managing container-based workloads
- **Containers** are lightweight isolated processes that run on the OS kernel, decoupled from infrastructure and portable across clouds — much lighter than VMs which are abstractions of physical hardware running via a hypervisor
- **Pod** is the smallest logical unit in Kubernetes; contains one or more containers running on a worker node
- **Control plane** nodes control and maintain cluster state; **worker nodes** run application workloads
- **Cluster** is a single computational unit consisting of multiple nodes
- **Namespaces** differentiate cluster resources — scoped to objects like deployments, services, pods; NOT applicable to cluster-wide resources (storage classes, nodes, persistent volumes)
- **Operators** are software extensions that manage applications using custom resources, acting as a control loop that continuously reconciles desired state with actual state
- **Declarative model**: Kubernetes defines desired state; Operators enforce it. **Imperative commands** can also modify cluster resources directly
- **Custom Resources** extend the Kubernetes API to customize clusters

## Commands and Syntax

- `kubectl` — CLI tool to interact with the kube-apiserver and define how workloads run
- `oc` — OpenShift CLI tool, compatible with `kubectl` but with additional features for OpenShift-specific functionality

## Relationships

| Kubernetes Component | Role |
|---|---|
| **kube-apiserver** | Validates and configures data for API objects |
| **etcd** | Stores cluster data |
| **kube-scheduler** | Allocates pods to nodes |
| **kube-controller-manager** | Governs cluster state |
| **kube-proxy** | Runs on every node, maintains network traffic between resources |
| **kubelet** | Runs on nodes, reads container manifests, ensures containers are running |
| **container runtime** | Must be installed on each node so pods can run |

| Kubernetes Resource | Role |
|---|---|
| **Service** | Exposes a running application on a set of pods |
| **ReplicaSet** | Maintains constant pod count |
| **Deployment** | Manages the lifecycle of an application |

- OpenShift Container Platform is built on Kubernetes — the API is **100% Kubernetes**
- OpenShift adds enterprise features: authentication, networking, security, monitoring, and log management
- Applications running on Kubernetes run identically on OpenShift with no changes required

## Exam-Relevant Points

- The OpenShift API is **100% Kubernetes** — no application changes needed to run on OpenShift vs. any other Kubernetes
- `oc` is compatible with `kubectl` but provides additional OpenShift-specific features
- **Namespaces** scope deployments, services, and pods — but **NOT** storage classes, nodes, or persistent volumes (cluster-wide resources)
- **Pod** is the smallest logical unit (not container)
- **etcd** stores cluster data; **kube-scheduler** allocates pods to nodes; **kube-controller-manager** governs cluster state
- **kubelet** runs on nodes and ensures defined containers are running
- **kube-proxy** runs on every node and maintains network traffic
- A **container runtime** must be installed on each node for pods to run
- OpenShift adds what Kubernetes lacks at the platform level: authentication, networking, security, monitoring, logs management
- Operators use the **control loop** pattern: compare desired state vs. actual state, then act to reconcile

