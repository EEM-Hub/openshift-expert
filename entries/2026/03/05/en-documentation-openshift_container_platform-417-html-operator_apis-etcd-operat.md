---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/etcd-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-etcd-operat.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:08



## Overview

The Etcd custom resource (`operator.openshift.io/v1`) configures the etcd operator in OpenShift Container Platform. It is a cluster-scoped, Compatibility Level 1 (stable) API that controls etcd cluster behavior including hardware speed tuning, logging levels, static pod revision management, and forced redeployments. The etcd operator manages etcd as a static pod on control plane nodes.

## Key Concepts

- **Etcd CR** is of kind `Etcd`, API group `operator.openshift.io/v1` — it configures the operator that manages the etcd cluster, not etcd itself directly
- **controlPlaneHardwareSpeed** — tunes etcd latency parameters (heartbeat interval, leader election timeouts); valid values: `""`, `"Standard"`, `"Slower"`; `"Slower"` allows the cluster to tolerate longer round-trip times between etcd members
- **managementState** — controls whether and how the operator manages etcd
- **logLevel** / **operatorLogLevel** — coarse-grained logging; valid values: `"Normal"`, `"Debug"`, `"Trace"`, `"TraceAll"`; logLevel applies to etcd (the operand), operatorLogLevel applies to the operator itself
- **failedRevisionLimit** / **succeededRevisionLimit** — control how many static pod installer revisions are retained; default is 5; `-1` means unlimited
- **forceRedeploymentReason** — a unique string to force redeployment of a previously failed static pod revision
- **unsupportedConfigOverrides** — overrides final operator-computed configuration; **unsupported by Red Hat**, blocks cluster upgrades, must be removed before upgrading
- **observedConfig** — sparse config the operator observed from cluster state; lives in `.spec` because it is input to the operator's reconciliation
- **nodeStatuses** — tracks per-node deployment state including current/target/failed revisions, failure counts, and fallback counts
- **Static pod model** — etcd runs as static pods managed by the installer; revisions represent deployment generations per node

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET    /apis/operator.openshift.io/v1/etcds          # list
POST   /apis/operator.openshift.io/v1/etcds          # create
DELETE /apis/operator.openshift.io/v1/etcds          # delete collection

# Named resource operations
GET    /apis/operator.openshift.io/v1/etcds/{name}
PUT    /apis/operator.openshift.io/v1/etcds/{name}
PATCH  /apis/operator.openshift.io/v1/etcds/{name}
DELETE /apis/operator.openshift.io/v1/etcds/{name}

# Status subresource
GET    /apis/operator.openshift.io/v1/etcds/{name}/status
PUT    /apis/operator.openshift.io/v1/etcds/{name}/status
PATCH  /apis/operator.openshift.io/v1/etcds/{name}/status
```

**Query parameters for write operations:**
- `dryRun=All` — process without persisting changes
- `fieldValidation` — `Ignore` (default <v1.23), `Warn` (default v1.23+), or `Strict`

## Relationships

- **Cluster etcd Operator** — this CR is the primary configuration input for the cluster-etcd-operator
- **Static Pods** — etcd runs as static pods on control plane nodes; the operator manages installer revisions per node
- **Control Plane Nodes** — `nodeStatuses` tracks deployment state per control plane node
- **Other operator.openshift.io/v1 CRs** — shares the same spec pattern (logLevel, managementState, observedConfig, unsupportedConfigOverrides) with other OpenShift operator CRs like KubeAPIServer, KubeControllerManager
- **Cluster Upgrades** — using `unsupportedConfigOverrides` blocks upgrades

## Exam-Relevant Points

- The `controlPlaneHardwareSpeed` field with value `"Slower"` is used to tune etcd for environments with higher network latency between control plane nodes
- `unsupportedConfigOverrides` is explicitly **not supported by Red Hat** and **blocks cluster upgrades** — must be removed before upgrading
- Default revision limits (failed and succeeded) are **5** when set to 0 or unset
- etcd is managed as **static pods** with a revision-based deployment model tracked per node
- Log levels for the **operand** (etcd) and the **operator** are configured separately via `logLevel` and `operatorLogLevel`
- The Etcd CR is **Compatibility Level 1** — stable within a major release for minimum 12 months or 3 minor releases
- `forceRedeploymentReason` is the mechanism to retry a failed etcd deployment with a new unique string

