---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/openshift_sandboxed_containers
source: sources/en-documentation-openshift_container_platform-421-html-openshift_sandboxed_conta.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:52

## Overview
OpenShift sandboxed containers is a feature of OpenShift Container Platform that provides built-in support for running Kata Containers as an additional optional container runtime. It adds hardware-virtualization-based isolation to container workloads, offering stronger security boundaries than standard Linux container isolation (cgroups/namespaces).

## Key Concepts
- **Kata Containers**: An open-source runtime that runs containers inside lightweight virtual machines (VMs), providing an additional layer of isolation via hardware virtualization.
- **Additional optional runtime**: Sandboxed containers are not the default runtime — they are deployed alongside the standard CRI-O/runc runtime and selected per-workload via a `RuntimeClass`.
- **RuntimeClass**: Kubernetes resource (`kata`) that allows pods to opt into the sandboxed runtime; specified in the pod spec's `runtimeClassName` field.
- **Operator-managed**: Deployed and managed via the **OpenShift sandboxed containers Operator** from OperatorHub.
- **Use cases**: Untrusted workloads, multi-tenant isolation, regulatory/compliance requirements, running code from external sources.
- **Trade-offs**: Stronger isolation at the cost of higher resource overhead (each pod gets its own lightweight VM with a dedicated kernel).

## Commands and Syntax
```yaml
# Pod spec using the sandboxed containers runtime
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed-pod
spec:
  runtimeClassName: kata
  containers:
  - name: app
    image: registry.example.com/app:latest
```

- Install the operator via OperatorHub → search "OpenShift sandboxed containers"
- Create a `KataConfig` custom resource to deploy Kata on worker nodes

## Relationships
- **CRI-O**: The container runtime interface that supports multiple OCI runtimes, including runc (default) and kata.
- **Node configuration**: Kata requires specific node capabilities (virtualization extensions); typically runs on bare-metal or nested-virt-capable nodes.
- **MachineConfig / MCO**: The operator may apply MachineConfig changes to prepare nodes for Kata.
- **Security context / SCCs**: Complements but is distinct from Security Context Constraints — sandboxed containers provide VM-level isolation rather than Linux kernel-level policy.
- **OpenShift Virtualization (KubeVirt)**: Both use virtualization but serve different purposes — KubeVirt runs full VMs as workloads, while sandboxed containers run standard container images in lightweight VMs for isolation.

## Exam-Relevant Points
- Sandboxed containers use **Kata Containers** to run pods inside lightweight VMs.
- Deployed via the **OpenShift sandboxed containers Operator**.
- Workloads opt in by setting `runtimeClassName: kata` in the pod spec.
- Provides **hardware-virtualization-based isolation** — stronger than namespace/cgroup isolation.
- The `KataConfig` CR triggers deployment of the Kata runtime on selected nodes.
- Available as an **optional, additional runtime** — does not replace the default container runtime.

