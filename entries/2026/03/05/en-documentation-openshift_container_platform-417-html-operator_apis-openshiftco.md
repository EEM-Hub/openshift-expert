---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/openshiftcontrollermanager-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-openshiftco.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:14



## Overview

The `OpenShiftControllerManager` is a cluster-scoped custom resource in the `operator.openshift.io/v1` API group that configures the operator responsible for managing the `openshift-controller-manager` component. It is a Compatibility Level 1 resource, meaning it is stable within a major release for at least 12 months or 3 minor releases.

## Key Concepts

- **Purpose**: Provides configuration for the operator that manages the `openshift-controller-manager`, which handles OpenShift-specific controllers (build, deployer, image, etc.) distinct from the upstream Kubernetes controller manager.
- **API Group/Version**: `operator.openshift.io/v1`
- **Resource type**: `object`, cluster-scoped (not namespaced)
- **Required field**: `spec`
- **Compatibility Level 1**: Stable API guaranteed for 12 months or 3 minor releases
- **`managementState`**: Controls whether the operator actively manages the component (e.g., `Managed`, `Unmanaged`, `Removed`)
- **`logLevel`** and **`operatorLogLevel`**: Coarse-grained logging controls with values `Normal`, `Debug`, `Trace`, `TraceAll` (default: `Normal`). `logLevel` targets the operand; `operatorLogLevel` targets the operator itself.
- **`unsupportedConfigOverrides`**: Overrides computed configuration — **unsupported by Red Hat**, blocks cluster upgrades, must be removed before upgrading
- **`observedConfig`**: Sparse config the controller has observed from cluster state; lives in `spec` because it's input to the operator's reconciliation
- **Status fields**: `conditions`, `generations`, `observedGeneration`, `readyReplicas`, `version`

## Commands and Syntax

```bash
# List all OpenShiftControllerManager resources
oc get openshiftcontrollermanagers

# View the resource details
oc get openshiftcontrollermanager cluster -o yaml

# Set log level to Debug
oc patch openshiftcontrollermanager cluster --type merge \
  -p '{"spec":{"logLevel":"Debug"}}'
```

**API Endpoints**:
| Endpoint | Methods |
|----------|---------|
| `/apis/operator.openshift.io/v1/openshiftcontrollermanagers` | GET, POST, DELETE (collection) |
| `/apis/operator.openshift.io/v1/openshiftcontrollermanagers/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/operator.openshift.io/v1/openshiftcontrollermanagers/{name}/status` | GET, PUT, PATCH |

## Relationships

- **Operator pattern**: Part of OpenShift's operator-managed infrastructure; the operator watches this CR and reconciles the `openshift-controller-manager` deployment accordingly
- **Related operators**: Similar pattern to `KubeControllerManager`, `OpenShiftAPIServer`, and other `operator.openshift.io/v1` resources
- **openshift-controller-manager**: The actual component being managed — handles OpenShift-specific controllers for builds, deployments, images, and service accounts
- **Cluster upgrades**: The `unsupportedConfigOverrides` field directly impacts upgrade eligibility

## Exam-Relevant Points

- The `unsupportedConfigOverrides` field **blocks cluster upgrades** and must be removed before upgrading — this is a commonly tested gotcha
- Valid `logLevel` values: `Normal`, `Debug`, `Trace`, `TraceAll` (know these for troubleshooting scenarios)
- `managementState` controls operator behavior — setting to `Unmanaged` stops the operator from reconciling changes
- The OpenShift controller manager is **separate** from the Kubernetes controller manager (`kube-controller-manager`) — they manage different sets of controllers
- Compatibility Level 1 means this API is stable and safe to use in automation
- The resource is typically named `cluster` (singleton pattern common across OpenShift operator CRs)

