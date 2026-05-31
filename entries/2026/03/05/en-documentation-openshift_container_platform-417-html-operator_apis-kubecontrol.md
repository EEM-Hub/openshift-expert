---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/kubecontrollermanager-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-kubecontrol.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:11



## Overview

The KubeControllerManager custom resource (`operator.openshift.io/v1`) configures the operator that manages the kube-controller-manager in OpenShift. It is a Compatibility Level 1 resource (stable within a major release for 12+ months or 3 minor releases). The kube-controller-manager is a core control plane component that runs controller loops (node controller, replication controller, endpoints controller, etc.), and this operator resource governs how it is deployed and configured as a static pod across control plane nodes.

## Key Concepts

- **API Group/Version**: `operator.openshift.io/v1` — part of the OpenShift operator API, not upstream Kubernetes
- **Singleton resource**: manages the cluster-wide kube-controller-manager operator
- **Static pod model**: uses a revision-based deployment model for static pods on control plane nodes
- **`failedRevisionLimit` / `succeededRevisionLimit`**: control how many static pod installer revisions are kept (default 5, -1 for unlimited)
- **`forceRedeploymentReason`**: provides a mechanism to force redeployment with a unique string, useful for recovering from failed deployments
- **`unsupportedConfigOverrides`**: allows overriding computed configuration but is **unsupported by Red Hat**, blocks cluster upgrades, and must be removed before upgrading
- **`useMoreSecureServiceCA`**: a one-way toggle (once true, cannot revert) that limits the service-ca.crt in SA token volumes to only service serving certificate CAs
- **`managementState`**: controls whether the operator actively manages the component
- **`logLevel` / `operatorLogLevel`**: coarse-grained logging with values `Normal`, `Debug`, `Trace`, `TraceAll`
- **`observedConfig`**: sparse config observed from cluster state, stored in spec as operator input
- **Node-level tracking**: `status.nodeStatuses[]` tracks per-node deployment state including current/target/failed revisions and error details

## Commands and Syntax

```bash
# Read the KubeControllerManager resource
oc get kubecontrollermanager cluster -o yaml

# Patch log level
oc patch kubecontrollermanager cluster --type=merge -p '{"spec":{"logLevel":"Debug"}}'

# Force redeployment
oc patch kubecontrollermanager cluster --type=merge \
  -p '{"spec":{"forceRedeploymentReason":"recovering from failed revision"}}'

# Enable more secure service CA (irreversible)
oc patch kubecontrollermanager cluster --type=merge \
  -p '{"spec":{"useMoreSecureServiceCA":true}}'
```

**API endpoints:**
- `GET/POST/DELETE /apis/operator.openshift.io/v1/kubecontrollermanagers`
- `GET/PUT/PATCH/DELETE /apis/operator.openshift.io/v1/kubecontrollermanagers/{name}`
- `GET/PUT/PATCH /apis/operator.openshift.io/v1/kubecontrollermanagers/{name}/status`

## Relationships

- **Kube Controller Manager Operator**: this CR is the configuration input for the operator that deploys and manages kube-controller-manager static pods
- **Static Pod Operators**: shares the same revision-based static pod pattern with KubeAPIServer and KubeScheduler operators
- **Control Plane Nodes**: `nodeStatuses` tracks deployment per control plane node, tying into node management
- **Service CA Operator**: `useMoreSecureServiceCA` interacts with the service-ca operator's certificate distribution
- **Cluster Upgrades**: `unsupportedConfigOverrides` blocks upgrades — directly related to upgrade/lifecycle management

## Exam-Relevant Points

- The `unsupportedConfigOverrides` field **blocks cluster upgrades** and must be removed before upgrading — Red Hat does not support its use
- `useMoreSecureServiceCA` is a **one-way toggle**: once set to `true`, it cannot be reverted to `false`
- Default revision limits are **5** (when set to 0 or unset); use **-1** for unlimited
- Valid log levels are: `Normal`, `Debug`, `Trace`, `TraceAll` (defaults to `Normal`)
- The resource is Compatibility Level 1 — stable for at least 12 months or 3 minor releases
- `forceRedeploymentReason` requires a **unique string** each time to trigger redeployment
- Per-node status tracking includes `currentRevision`, `targetRevision`, `lastFailedRevision`, and `lastFallbackCount` — useful for diagnosing control plane rollout issues

