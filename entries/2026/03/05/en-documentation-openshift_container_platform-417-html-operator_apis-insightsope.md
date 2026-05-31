---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/insightsoperator-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-insightsope.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:10



## Overview

The InsightsOperator custom resource (`operator.openshift.io/v1`) is a cluster-wide singleton that configures and reports status for the Insights Operator in OpenShift. The Insights Operator gathers anonymized cluster data and sends it to Red Hat Insights for health check analysis, providing recommendations via the Insights Advisor. This is a Compatibility Level 1 API (stable within a major release for 12+ months or 3 minor releases).

## Key Concepts

- **InsightsOperator** is a cluster-scoped resource under the `operator.openshift.io/v1` API group
- **spec** controls desired behavior: log levels, management state, observed config, and unsupported config overrides
- **logLevel** and **operatorLogLevel** accept: `"Normal"`, `"Debug"`, `"Trace"`, `"TraceAll"` (default: `"Normal"`) — logLevel is for the operand, operatorLogLevel is for the operator itself
- **managementState** controls whether/how the operator manages the component (e.g., Managed, Unmanaged, Removed)
- **unsupportedConfigOverrides** overlays config in order: hardcoded defaults → observedConfig → unsupportedConfigOverrides
- **status.gatherStatus** tracks the last data gathering event — includes per-gatherer status, duration, and timestamp
- **status.insightsReport** contains health check results from Red Hat Insights analysis, including `downloadedAt` timestamp and `healthChecks` array
- **healthChecks** have a `totalRisk` score (1–4, higher = more critical), a `state` (enabled/disabled), `description`, and `advisorURI` link
- An empty `insightsReport` or `gatherStatus` means no data gathering has occurred yet (common in disconnected clusters)

## Commands and Syntax

```bash
# List InsightsOperator resources
oc get insightsoperators

# View the InsightsOperator configuration
oc get insightsoperator cluster -o yaml

# API endpoint for collection operations
GET/POST/DELETE /apis/operator.openshift.io/v1/insightsoperators

# API endpoint for individual resource
GET/PUT/PATCH/DELETE /apis/operator.openshift.io/v1/insightsoperators/{name}

# Status and scale sub-resources
GET/PUT/PATCH /apis/operator.openshift.io/v1/insightsoperators/{name}/status
GET/PUT/PATCH /apis/operator.openshift.io/v1/insightsoperators/{name}/scale
```

## Relationships

- **Insights Advisor**: The operator sends gathered data to Red Hat Insights; results come back as health checks with advisor URIs
- **Operator Framework**: Follows the standard OpenShift operator pattern with `managementState`, `observedConfig`, conditions, and generation tracking — same structure as other `operator.openshift.io/v1` resources (e.g., ClusterCSIDriver, Console)
- **Cluster Health Monitoring**: Health checks feed into cluster monitoring and support workflows
- **Disconnected Clusters**: Empty `insightsReport.downloadedAt` indicates the cluster may be disconnected or has data gathering disabled
- **Standard Conditions**: Uses `Available`, `Progressing`, `Degraded` condition types consistent with other OpenShift operators

## Exam-Relevant Points

- The InsightsOperator API group is `operator.openshift.io/v1` — not `config.openshift.io`
- Valid log levels are `Normal`, `Debug`, `Trace`, `TraceAll` — know these for troubleshooting scenarios
- `managementState` controls the operator lifecycle (Managed/Unmanaged/Removed)
- Health check `totalRisk` ranges from 1–4; higher values indicate more important issues
- The `unsupportedConfigOverrides` field is explicitly unsupported — using it may void support
- Config override precedence: hardcoded defaults → observedConfig → unsupportedConfigOverrides
- Empty `gatherStatus` or `insightsReport` means no gathering has occurred — relevant for disconnected cluster scenarios
- The resource supports `dryRun` and `fieldValidation` parameters on mutating API calls

