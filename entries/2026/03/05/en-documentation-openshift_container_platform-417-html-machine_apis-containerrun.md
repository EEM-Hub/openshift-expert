---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/machine_apis/containerruntimeconfig-machineconfiguration-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-machine_apis-containerrun.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:00



## Overview

The `ContainerRuntimeConfig` is a custom resource in OpenShift (API group `machineconfiguration.openshift.io/v1`) that allows administrators to customize the container runtime (CRI-O) configuration on cluster nodes. It targets specific `MachineConfigPool`s via label selectors and exposes tunable parameters such as log levels, log size limits, PID limits, overlay size, and the default OCI runtime.

## Key Concepts

- **ContainerRuntimeConfig** is a cluster-scoped resource — Compatibility Level 1 (stable within a major release for 12+ months or 3 minor releases)
- The `spec` field is required and must include `containerRuntimeConfig`
- **machineConfigPoolSelector** determines which MachineConfigPools the config applies to; a `nil` selector selects **no pools** (important gotcha)
- Selector supports both `matchLabels` and `matchExpressions` (ANDed together)
- `matchExpressions` operators: `In`, `NotIn`, `Exists`, `DoesNotExist`
- **Status conditions** track the controller's reconciliation state, with fields: `type`, `status` (True/False/Unknown), `reason`, `message`, `lastTransitionTime`
- `observedGeneration` in status indicates what generation the controller has processed

## Commands and Syntax

**Tuneable container runtime parameters** (`.spec.containerRuntimeConfig`):

| Parameter | Type | Notes |
|-----------|------|-------|
| `defaultRuntime` | string | Name of the default OCI runtime |
| `logLevel` | string | `fatal`, `panic`, `error`, `warn`, `info`, `debug` |
| `logSizeMax` | int-or-string | Max container log file size; negative = no limit; if positive, must be >= 8192 |
| `overlaySize` | int-or-string | Max container image size (default: 10GB) |
| `pidsLimit` | integer | Max processes allowed in a container |

**API Endpoints:**

```
# Collection
GET/POST/DELETE  /apis/machineconfiguration.openshift.io/v1/containerruntimeconfigs

# Individual resource
GET/PUT/PATCH/DELETE  /apis/machineconfiguration.openshift.io/v1/containerruntimeconfigs/{name}

# Status subresource
GET/PUT/PATCH  /apis/machineconfiguration.openshift.io/v1/containerruntimeconfigs/{name}/status
```

## Relationships

- **MachineConfigPool**: ContainerRuntimeConfig targets pools via `machineConfigPoolSelector` — the MCO renders the final machine config based on this binding
- **Machine Config Operator (MCO)**: The controller that reconciles ContainerRuntimeConfig objects and generates the underlying MachineConfig
- **CRI-O**: The actual container runtime being configured on RHCOS nodes
- **MachineConfig**: ContainerRuntimeConfig is a higher-level abstraction that produces MachineConfig resources with the appropriate CRI-O drop-in configuration

## Exam-Relevant Points

- A **nil `machineConfigPoolSelector`** selects **no pools** — you must explicitly label-match to apply the config
- `logSizeMax` must be **>= 8192** if set to a positive value (to match conmon's read buffer)
- Default `overlaySize` is **10GB**
- Valid `logLevel` values: `fatal`, `panic`, `error`, `warn`, `info`, `debug`
- The resource belongs to API group `machineconfiguration.openshift.io/v1`
- ContainerRuntimeConfig is how you customize CRI-O settings **without writing raw MachineConfig** — it's the declarative, supported approach
- `pidsLimit` controls per-container process limits (relevant for workload isolation and security)

