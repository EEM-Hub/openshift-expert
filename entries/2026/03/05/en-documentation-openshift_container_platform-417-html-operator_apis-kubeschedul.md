---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/kubescheduler-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-kubeschedul.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:11



## Overview
The KubeScheduler custom resource (`operator.openshift.io/v1`) configures the operator that manages the Kubernetes scheduler in OpenShift. It is a Compatibility Level 1 API, meaning it is stable within a major release for at least 12 months or 3 minor releases. The operator uses a static pod model with revision tracking across individual nodes.

## Key Concepts
- **KubeScheduler** is an operator-managed resource — the operator watches this CR and reconciles the scheduler's desired state
- Deployed as **static pods** with a revision-based deployment model (revisions are tracked per node)
- `spec.managementState` controls whether the operator actively manages the scheduler component
- `spec.logLevel` and `spec.operatorLogLevel` provide coarse-grained logging control with values: `Normal`, `Debug`, `Trace`, `TraceAll`
- `spec.unsupportedConfigOverrides` allows overriding computed config but is **unsupported by Red Hat** and **blocks cluster upgrades**
- `spec.forceRedeploymentReason` can force redeployment by providing a unique string — useful for retrying failed deployments
- Revision limits (`failedRevisionLimit`, `succeededRevisionLimit`) default to 5; set to -1 for unlimited
- `status.nodeStatuses[]` tracks deployment state per node, including current/target/failed revisions and failure details
- `status.generations[]` tracks resource generation for reconciliation decisions

## Commands and Syntax
**API Endpoints:**
- `GET/POST/DELETE /apis/operator.openshift.io/v1/kubeschedulers` — list, create, or delete collection
- `GET/PUT/PATCH/DELETE /apis/operator.openshift.io/v1/kubeschedulers/{name}` — CRUD on specific instance
- `GET/PUT/PATCH /apis/operator.openshift.io/v1/kubeschedulers/{name}/status` — status subresource

**Query parameters:**
- `dryRun=All` — validate without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)

## Relationships
- Part of the **operator.openshift.io/v1** API group alongside similar operator CRs (KubeAPIServer, KubeControllerManager, OpenShiftAPIServer)
- Follows the same **static pod operator pattern** used by other control plane components — revision-based rolling deployment across master nodes
- `observedConfig` is populated by the operator from cluster state (e.g., Scheduler config CR) and fed back as input
- Relates to the **Scheduler** config API (`config.openshift.io/v1`) which defines scheduling profiles and policies at a higher level

## Exam-Relevant Points
- `unsupportedConfigOverrides` **blocks cluster upgrades** and must be removed before upgrading
- Default revision limits are **5** for both failed and succeeded revisions
- The KubeScheduler operator manages the scheduler as **static pods** on control plane nodes
- Valid `logLevel` values: **Normal, Debug, Trace, TraceAll**
- `managementState` controls whether the operator manages the component (values: Managed, Unmanaged, Removed)
- Node-level deployment tracking via `nodeStatuses` provides per-node visibility into revision rollout, including failure reasons and fallback counts
- Compatibility Level 1 = stable for minimum 12 months or 3 minor releases

