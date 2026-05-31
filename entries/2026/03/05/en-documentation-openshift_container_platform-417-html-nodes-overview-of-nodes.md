---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/nodes/overview-of-nodes
source: sources/en-documentation-openshift_container_platform-417-html-nodes-overview-of-nodes.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:56

## Overview
This page provides a foundational overview of nodes, pods, and containers in OpenShift Container Platform 4.17. It describes the architecture of worker and control plane nodes, the key components running on each node (CRI-O, kubelet, kube-proxy, DNS), and the operations administrators and developers can perform on nodes, pods, and containers — including scheduling, autoscaling, and resource management.

## Key Concepts
- **Node**: A virtual or bare-metal machine in a Kubernetes cluster. Worker nodes host application pods; control plane nodes run cluster management services.
- **Pod**: One or more containers deployed together on a node, sharing resources (volumes, IP addresses). Smallest compute unit in OpenShift.
- **Container**: Lightweight executable image comprising software and all dependencies. OpenShift uses **CRI-O** on RHCOS nodes and **containerd** on Windows nodes (via WMCO).
- **Kubelet**: Runs on each node, reads container manifests, ensures containers are running, manages network rules and port forwarding. Only manages Kubernetes-created containers.
- **Kube-proxy**: Runs on every node, maintains network traffic between Kubernetes resources, ensures network isolation and accessibility.
- **Cluster DNS**: Serves DNS records for Kubernetes services; automatically included in container DNS searches.
- **Init containers**: Specialized containers that run before application containers; used for setup tasks not present in the application image.
- **Daemon set**: Ensures a replica of a pod runs on eligible nodes across the cluster.
- **Garbage collection**: Cleanup of terminated containers and unreferenced images to free node resources.

## Commands and Syntax
No specific CLI commands are shown on this page, but it references operations available via `oc` CLI and the web console:
- List all nodes in a cluster
- Get node info (memory, CPU, health, status, age)
- List pods running on a node
- List pods associated with a project (replicas, restarts, status, age)
- View pod usage statistics (CPU, memory, storage)
- Copy files to/from containers
- Execute remote commands in containers
- Use port forwarding to access container applications

## Relationships
- **Node Tuning Operator** — manages node-level kernel tuning via TuneD daemons (one per node)
- **Self Node Remediation Operator** — identifies and reboots unhealthy nodes
- **Scheduling features**: pod affinity/anti-affinity, node affinity, node selectors, taints & tolerations, pod topology spread constraints, secondary scheduler, descheduler
- **Autoscaling** connects to three mechanisms:
  - **HPA** — scales pods based on CPU/memory metrics
  - **VPA** — adjusts pod resource requests/limits based on historical usage
  - **Custom Metrics Autoscaler** — scales based on custom (non-CPU/memory) metrics
- **Device plugins** — gRPC services on nodes that provide access to hardware resources
- **Secrets** — provide sensitive data to pods
- **Remote worker nodes** — worker nodes at the network edge with special management considerations

## Exam-Relevant Points
- OpenShift uses **CRI-O** as the container runtime on RHCOS nodes (not Docker). Windows nodes use **containerd** via WMCO.
- Kubelet only manages containers created by Kubernetes.
- Three autoscaling tools: **HPA** (horizontal, CPU/memory-based), **VPA** (vertical, adjusts resource requests), **Custom Metrics Autoscaler** (non-CPU/memory metrics).
- **Taints** are on nodes; **tolerations** are on pods. They work together to control scheduling.
- A pod is immutable once defined and running — you cannot change it.
- Daemon sets ensure one pod replica per eligible node (useful for logging, monitoring, shared storage).
- Node Tuning Operator uses **TuneD** daemons, runs one per node across all nodes.
- Control plane nodes in OpenShift contain more than just standard Kubernetes services.
- Init containers run **before** application containers and are used for setup/utilities not in the app image.

