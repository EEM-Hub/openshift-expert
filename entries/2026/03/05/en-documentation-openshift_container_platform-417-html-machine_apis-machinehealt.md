---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/machinehealthcheck-machine-openshift-io-v1beta1
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-machinehealt.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:04



## Overview

The MachineHealthCheck resource (`machine.openshift.io/v1beta1`) defines a policy for automatically detecting and remediating unhealthy machines in an OpenShift cluster. It uses label selectors to target machines, monitors node conditions against configurable thresholds, and triggers remediation when conditions are met — subject to a `maxUnhealthy` safety circuit breaker.

## Key Concepts

- **MachineHealthCheck (MHC)** is a namespaced resource at API group `machine.openshift.io/v1beta1`, compatibility level 2 (stable within a major release for 9 months or 3 minor releases).
- **`selector`** — Label selector matching machines to monitor. An empty selector matches **all** machines.
- **`unhealthyConditions`** — List of node condition type/status/timeout tuples combined with logical OR. If **any** condition is in the specified status for at least the timeout duration, the node is unhealthy.
- **`maxUnhealthy`** — Safety circuit breaker; accepts an integer or percentage. Remediation stops if more than this many selected machines are unhealthy. Both `0` and `0%` block all remediation.
- **`nodeStartupTimeout`** — Duration after which a Machine without a corresponding Node is considered failed. Set explicitly to `"0"` to disable startup checks.
- **`remediationTemplate`** — Optional reference to an external remediation template (e.g., from an infrastructure provider). When set, the MHC controller creates an object from the template and delegates remediation to an external controller.
- **Status fields**: `currentHealthy`, `expectedMachines`, `remediationsAllowed`, and `conditions`.

## Commands and Syntax

**API endpoints:**
```
# List all MHCs across namespaces
GET /apis/machine.openshift.io/v1beta1/machinehealthchecks

# CRUD within a namespace
GET|POST|DELETE /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinehealthchecks
GET|PUT|PATCH|DELETE /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinehealthchecks/{name}

# Status subresource
GET|PUT|PATCH /apis/machine.openshift.io/v1beta1/namespaces/{namespace}/machinehealthchecks/{name}/status
```

**Duration string format** (used by `nodeStartupTimeout` and `unhealthyConditions[].timeout`):
```
"300ms", "1.5h", "2h45m"
Valid units: ns, us (µs), ms, s, m, h
```

**Example unhealthyCondition structure:**
```yaml
unhealthyConditions:
  - type: Ready
    status: "False"
    timeout: "300s"
  - type: Ready
    status: Unknown
    timeout: "300s"
```

## Relationships

- **Machine API** — MHC selects and acts on `Machine` objects; depends on the Machine API Operator.
- **Node conditions** — MHC monitors Kubernetes Node conditions (e.g., `Ready`, `MemoryPressure`) to determine health.
- **MachineSets** — MHCs typically target machines belonging to a MachineSet via label selectors; remediated machines are replaced by the MachineSet controller.
- **External remediation** — Via `remediationTemplate`, integrates with external remediation providers (e.g., Metal³ for bare metal, or custom controllers).
- **Cluster Autoscaler** — Interacts with autoscaling; unhealthy nodes may affect scaling decisions.

## Exam-Relevant Points

- An **empty selector** matches all machines — a common gotcha.
- `maxUnhealthy` acts as a **circuit breaker** to prevent cascading remediation (e.g., during a network partition). Setting it to `0` or `0%` blocks all remediation.
- Setting `nodeStartupTimeout` to `"0"` **disables** startup health checks (machines without nodes won't be remediated).
- Unhealthy conditions are OR'd — meeting **any single** condition triggers unhealthy status.
- The `remediationTemplate` field is **optional**; without it, the default Machine API remediation (delete and recreate) is used.
- MHC is a **namespaced** resource — typically created in `openshift-machine-api`.
- The API version is `v1beta1` — still beta, compatibility level 2.
- Status field `remediationsAllowed` shows how many more remediations can occur before `maxUnhealthy` short-circuits.

