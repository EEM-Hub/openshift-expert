---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/edge_computing/cnf-talm-for-cluster-updates
source: sources/en-documentation-openshift_container_platform-417-html-edge_computing-cnf-talm-f.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:00

## Overview

The Topology Aware Lifecycle Manager (TALM) is an operator for OpenShift Container Platform that orchestrates the software lifecycle of multiple managed clusters. It uses Red Hat Advanced Cluster Management (RHACM) policies to perform phased, batched rollouts of updates and day-two operations, minimizing service disruptions across large cluster fleets. TALM's core resource is the `ClusterGroupUpgrade` CR, which defines which clusters to update, in what order, and with which policies.

## Key Concepts

- **TALM** manages deployment of RHACM policies across one or more OCP clusters in controlled batches
- **ClusterGroupUpgrade (CGU)** CR is the primary resource — defines clusters, policies, concurrency, canaries, timeouts, and actions
- **Remediation plan** — TALM builds this from the CGU CR; canary clusters go first (each as a single-cluster batch), then remaining clusters in batches of `maxConcurrency`
- **Canary clusters** — updated first, one at a time; any failure in a canary stops the entire update process
- **`enable` field** — controls when updates start; set to `false` to prepare, `true` to execute. Spec changes only allowed when `enable: false`
- **`batchTimeoutAction`** — `continue` (default, skip failing cluster) or `abort` (stop all remediation)
- **Batch timeout** = `spec.remediationStrategy.timeout` divided by number of batches
- **Managed policies** are applied in order listed in `managedPolicies` field, one at a time per cluster
- **Pre-caching** — for SNO clusters with limited bandwidth; set `preCaching: true`; TALM checks disk space before caching images
- **Policies must have `remediationAction: inform`** — TALM handles the enforce lifecycle
- **After completion**, a new CGU CR must be created for subsequent updates (same CGU won't re-update a cluster)
- **Actions**: `beforeEnable` (e.g., add labels) and `afterCompletion` (e.g., add/delete labels, delete objects)
- Requires **RHACM 2.9 or later**

## Commands and Syntax

**Install TALM via CLI:**
```yaml
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-topology-aware-lifecycle-manager-subscription
  namespace: openshift-operators
spec:
  channel: "stable"
  name: topology-aware-lifecycle-manager
  source: redhat-operators
  sourceNamespace: openshift-marketplace
```
```bash
oc create -f talm-subscription.yaml
oc get csv -n openshift-operators
oc get deploy -n openshift-operators
```

**Key CGU CR fields:**
```yaml
apiVersion: ran.openshift.io/v1alpha1
kind: ClusterGroupUpgrade
spec:
  clusters:
    - spoke1
  clusterLabelSelectors:
    - matchExpressions:
      - key: label1
        operator: In
        values: [value1a, value1b]
  enable: false
  managedPolicies:
    - talm-policy
  preCaching: false
  remediationStrategy:
    canaries:
      - spoke1
    maxConcurrency: 2
    timeout: 240
  batchTimeoutAction: continue
  actions:
    beforeEnable:
      addClusterLabels:
        upgrade-running: ""
    afterCompletion:
      addClusterLabels:
        upgrade-done: ""
      deleteClusterLabels:
        upgrade-running: ""
      deleteObjects: true
```

**Status conditions to monitor:** `ClustersSelected`, `Validated`, `PrecacheSpecValid`, `PrecachingSucceeded`, `Progressing`, `Succeeded`

## Relationships

- **RHACM** — TALM depends on RHACM for policy management and cluster inventory; requires RHACM 2.9+
- **GitOps ZTP** — policies can be auto-generated via `PolicyGenerator` or `PolicyGenTemplate` CRDs (PolicyGenerator is Tech Preview)
- **Single-Node OpenShift (SNO)** — pre-caching feature specifically targets SNO clusters with limited bandwidth
- **Operator subscriptions** — TALM provides additional functionality to approve manual Operator update approvals
- **Edge computing** — TALM is a key component of the edge computing lifecycle management stack
- Installed into **openshift-operators** namespace; controller pod is `cluster-group-upgrades-controller-manager`

## Exam-Relevant Points

- TALM requires RHACM 2.9+ and `cluster-admin` privileges
- Policies used with TALM must have `remediationAction: inform` (not enforce)
- `maxConcurrency` controls batch size; batch timeout = total timeout / number of batches
- Canary clusters are always updated first, each in its own batch; canary failure stops the entire update
- `batchTimeoutAction` defaults to `continue` (skip failing clusters); can be set to `abort`
- `enable: false` → prepare and validate; `enable: true` → start remediation. Spec changes only when disabled
- A completed CGU CR cannot be reused — a new one must be created for subsequent updates
- Pre-caching (`preCaching: true`) is for SNO clusters with limited bandwidth; TALM checks disk space first
- Policies are applied in the order listed in `managedPolicies`, one at a time per cluster
- Cluster selection uses `clusters`, `clusterLabelSelectors`, and `clusterSelector` fields (combined)
- TALM removes all enforce policies after timeout elapses
- The controller deployment name is `cluster-group-upgrades-controller-manager` in `openshift-operators`

