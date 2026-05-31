---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/kubeapiserver-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-kubeapiserv.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:11



## Overview

The KubeAPIServer custom resource (`operator.openshift.io/v1`) configures the operator that manages the Kubernetes API server in OpenShift. It is a cluster-scoped, Compatibility Level 1 resource (stable within a major release for 12+ months or 3 minor releases). The operator uses a static pod deployment model with revision tracking across individual nodes.

## Key Concepts

- **KubeAPIServer** is an operator-managed resource — it does not directly configure kube-apiserver flags but tells the operator *how* to manage the API server
- **Static pod installer model**: The API server runs as a static pod on control plane nodes; the operator rolls out new revisions when configuration changes
- **Revision tracking**: Each configuration change creates a new revision; `nodeStatuses` tracks which revision each node is running, targeting, or failed on
- **`unsupportedConfigOverrides`**: Allows overriding computed configuration but is **unsupported by Red Hat**, blocks cluster upgrades, and must be removed before upgrading
- **`observedConfig`**: A sparse config the operator observed from cluster state — lives in `.spec` because it's an input to the operator's reconciliation
- **`managementState`**: Controls whether the operator actively manages the component (Managed, Unmanaged, Removed)
- **Log levels**: Both `logLevel` (for the operand) and `operatorLogLevel` (for the operator itself) support: Normal, Debug, Trace, TraceAll
- **`serviceAccountIssuers`**: Tracks current and previously-trusted service account token issuers with a default 24h expiration for old issuers
- **Revision limits**: `failedRevisionLimit` and `succeededRevisionLimit` control how many old static pod revisions are kept (default 5)

## Commands and Syntax

```bash
# Read the KubeAPIServer operator resource
oc get kubeapiserver cluster -o yaml

# API endpoint to list
GET /apis/operator.openshift.io/v1/kubeapiservers

# API endpoint for a specific instance
GET /apis/operator.openshift.io/v1/kubeapiservers/{name}

# Read status sub-resource
GET /apis/operator.openshift.io/v1/kubeapiservers/{name}/status

# Force redeployment (via patch)
oc patch kubeapiserver cluster --type=merge -p \
  '{"spec":{"forceRedeploymentReason":"reason-string-'$(date +%s)'"}}'
```

## Relationships

- **Cluster Operators**: Part of the `kube-apiserver` cluster operator; similar pattern used by `KubeControllerManager`, `KubeScheduler`, and `OpenShiftAPIServer` operators
- **Static Pods**: Managed via the static pod installer controller; revision model shared with other control plane operators
- **Service Account Issuers**: Ties into Kubernetes service account token volume projection and bound service account tokens
- **Cluster Upgrades**: `unsupportedConfigOverrides` directly blocks upgrades — critical operational dependency
- **Node Management**: `nodeStatuses` links to control plane node health and rollout status

## Exam-Relevant Points

- The KubeAPIServer resource name is always `cluster` (singleton pattern for OpenShift operators)
- `unsupportedConfigOverrides` **blocks cluster upgrades** and must be removed before upgrading
- Default revision limits (failed and succeeded) are **5** when set to 0 or unset
- `forceRedeploymentReason` requires a **unique string** each time to trigger a new rollout
- `managementState` controls operator behavior: Managed (active), Unmanaged (hands-off), Removed
- Valid log levels: **Normal, Debug, Trace, TraceAll** (applies to both operand and operator)
- The API group is `operator.openshift.io/v1` — not `config.openshift.io`
- Service account issuer trust has a **24-hour default expiration** for previously-used issuers
- `observedConfig` is in `.spec` (not `.status`) because it serves as input to the operator's reconciliation loop

