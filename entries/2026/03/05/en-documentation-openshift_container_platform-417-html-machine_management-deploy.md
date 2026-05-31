---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_management/deploying-machine-health-checks
source: sources/en-documentation-openshift_container_platform-417-html-machine_management-deploy.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:08

## Overview
Machine Health Checks (MHC) in OpenShift Container Platform provide automated remediation of unhealthy machines in a cluster. A `MachineHealthCheck` resource defines conditions to monitor (e.g., node `NotReady` status), and when a machine fails the check, it is automatically deleted and replaced. For bare metal clusters, power-based remediation (power-cycling via BMC) is available as an alternative to full reprovisioning.

## Key Concepts
- **MachineHealthCheck (MHC)** — a `machine.openshift.io/v1beta1` resource that defines health conditions and targets a set of machines via label selectors
- **Remediation** — when a machine fails health checks, the controller drains the node and deletes the machine; a new one is created to replace it
- **Only one node** is drained and deleted at a time to limit disruption
- **`maxUnhealthy`** — threshold (integer or percentage) that stops remediation if exceeded; prevents cascading deletions during large-scale failures (short-circuiting)
  - If unset, defaults to `100%` (all machines can be remediated)
  - For control plane MHCs, set to `1` to prevent action when multiple control plane nodes appear unhealthy
  - Percentage values are **rounded down**
- **`nodeStartupTimeout`** — how long to wait for a node to join the cluster before marking the machine unhealthy
- **`unhealthyConditions`** — list of node conditions (type + status + timeout) that trigger remediation
- MHCs only apply to machines managed by **compute machine sets** or **control plane machine sets**
- Machine API must be operational; clusters with infrastructure platform type `none` cannot use MHCs

## Commands and Syntax

**Check cluster platform type:**
```bash
oc get infrastructure cluster -o jsonpath='{.status.platform}'
```

**Apply a MachineHealthCheck:**
```bash
oc apply -f healthcheck.yml
```

**Sample MachineHealthCheck (cloud-based):**
```yaml
apiVersion: machine.openshift.io/v1beta1
kind: MachineHealthCheck
metadata:
  name: example
  namespace: openshift-machine-api
spec:
  selector:
    matchLabels:
      machine.openshift.io/cluster-api-machine-role: <role>
      machine.openshift.io/cluster-api-machine-type: <role>
      machine.openshift.io/cluster-api-machineset: <cluster_name>-<label>-<zone>
  unhealthyConditions:
  - type: "Ready"
    timeout: "300s"
    status: "False"
  - type: "Ready"
    timeout: "300s"
    status: "Unknown"
  maxUnhealthy: "40%"
  nodeStartupTimeout: "10m"
```

**Bare metal annotation-based remediation** — add annotation:
```yaml
metadata:
  annotations:
    machine.openshift.io/remediation-strategy: external-baremetal
```

**Bare metal metal3-based remediation** — reference a `Metal3RemediationTemplate`:
```yaml
spec:
  remediationTemplate:
    apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
    kind: Metal3RemediationTemplate
    name: metal3-remediation-template
    namespace: openshift-machine-api
```

**Sample Metal3RemediationTemplate:**
```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: Metal3RemediationTemplate
metadata:
  name: metal3-remediation-template
  namespace: openshift-machine-api
spec:
  template:
    spec:
      strategy:
        type: Reboot
        retryLimit: 1
        timeout: 5m0s
```

## Relationships
- **Machine Sets / Control Plane Machine Sets** — MHCs target machines owned by these; unmanaged machines cannot be remediated
- **Machine API** — MHCs require a functional Machine API; UPI clusters need additional validation
- **Node Problem Detector** — can surface permanent conditions that MHCs monitor
- **Bare Metal / BMC** — power-based remediation uses Baseboard Management Controller credentials for power-cycling instead of reprovisioning
- **etcd** — reason `maxUnhealthy: 1` is recommended for control plane; multiple unhealthy control plane nodes may indicate etcd degradation
- **IPI (Installer-Provisioned Infrastructure)** — required for bare metal power-based remediation

## Exam-Relevant Points
- MHCs live in the `openshift-machine-api` namespace
- `maxUnhealthy` defaults to `100%` if not set — remediation always proceeds
- For control plane MHCs, `maxUnhealthy` should be set to `1`
- Percentage-based `maxUnhealthy` values are **rounded down**
- A machine with `Failed` phase is remediated **immediately**
- If a node is removed from the cluster, MHC considers the machine unhealthy and remediates immediately
- If a node doesn't join within `nodeStartupTimeout`, the machine is remediated
- Only **one node at a time** is drained and deleted
- Bare metal has two remediation strategies: **annotation-based** (`external-baremetal` annotation) and **metal3-based** (`Metal3RemediationTemplate`) — they are mutually exclusive
- Both bare metal strategies power-cycle rather than reprovision; if power operations fail, reprovisioning is triggered (except for control plane or externally provisioned nodes)
- Platform type `none` cannot use Machine API — this cannot be changed post-install

