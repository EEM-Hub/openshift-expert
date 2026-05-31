---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/openshiftapiserver-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-openshiftap.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:13



## Overview

The `OpenShiftAPIServer` is a cluster-scoped custom resource in the `operator.openshift.io/v1` API group that configures the operator managing the `openshift-apiserver` component. It is a Compatibility Level 1 resource, meaning it is stable within a major release for at least 12 months or 3 minor releases. The OpenShift API Server is distinct from the Kubernetes API server and serves OpenShift-specific API resources.

## Key Concepts

- **Resource type**: `OpenShiftAPIServer` — a singleton operator configuration object (kind `OpenShiftAPIServer`, apiVersion `operator.openshift.io/v1`)
- **Purpose**: Provides configuration for the operator that manages the `openshift-apiserver` component
- **`spec.managementState`**: Controls whether the operator actively manages the component (e.g., `Managed`, `Unmanaged`, `Removed`)
- **`spec.logLevel`**: Intent-based logging for the operand; valid values: `Normal`, `Debug`, `Trace`, `TraceAll` (default: `Normal`)
- **`spec.operatorLogLevel`**: Separate log level for the operator itself (same valid values)
- **`spec.observedConfig`**: A sparse config observed from cluster state, used as input to operator reconciliation
- **`spec.unsupportedConfigOverrides`**: Overrides the final computed configuration — **unsupported by Red Hat**, blocks cluster upgrades, must be removed before upgrading
- **`status.conditions`**: Standard operator conditions array with `type`, `status`, `reason`, `message`, `lastTransitionTime`
- **`status.readyReplicas`**: Number of replicas at the desired state
- **`status.latestAvailableRevision`**: Latest revision used as suffix for revisioned secrets (e.g., encryption-config); new revisions trigger pod redeployments
- **`status.generations[]`**: Tracks generation for resources to determine when reconciliation is needed; includes `group`, `resource`, `namespace`, `name`, `lastGeneration`, and `hash` (for content-sensitive resources like secrets/configmaps)

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/operator.openshift.io/v1/openshiftapiservers` | `GET` (list), `POST` (create), `DELETE` (delete collection) |
| `/apis/operator.openshift.io/v1/openshiftapiservers/{name}` | `GET`, `PUT`, `PATCH`, `DELETE` |
| `/apis/operator.openshift.io/v1/openshiftapiservers/{name}/status` | `GET`, `PUT`, `PATCH` |

**Query parameters for write operations:**
- `dryRun=All` — process all dry run stages without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)

**Example: read the OpenShift API Server operator config:**
```bash
oc get openshiftapiservers.operator.openshift.io cluster -o yaml
```

## Relationships

- **OpenShift API Server vs. Kubernetes API Server**: The OpenShift API Server handles OpenShift-specific APIs (e.g., Routes, DeploymentConfigs, Builds), while the Kubernetes API Server handles core Kubernetes resources. Both are managed by separate operators.
- **Operator framework**: Follows the same operator pattern as `KubeAPIServer`, `OpenShiftController`, `Authentication`, and other `operator.openshift.io/v1` resources
- **Encryption**: `latestAvailableRevision` relates to encryption-config secrets, connecting to etcd encryption for API resources
- **Cluster upgrades**: `unsupportedConfigOverrides` blocks upgrades — directly ties to cluster lifecycle management

## Exam-Relevant Points

- The `unsupportedConfigOverrides` field **blocks cluster upgrades** and must be removed before upgrading; it is **not supported by Red Hat**
- Valid log levels are: `Normal`, `Debug`, `Trace`, `TraceAll` — applies to both `logLevel` (operand) and `operatorLogLevel` (operator)
- Compatibility Level 1 means stable for **minimum 12 months or 3 minor releases** (whichever is longer)
- The `managementState` field controls operator behavior toward its operand
- The resource is cluster-scoped (not namespaced) and typically has a single instance named `cluster`
- New `latestAvailableRevision` values trigger **pod redeployments**
- `fieldValidation=Strict` will reject requests containing unknown or duplicate fields

