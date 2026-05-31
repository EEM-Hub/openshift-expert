---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/serviceca-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-serviceca-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:15



## Overview

The ServiceCA resource (`operator.openshift.io/v1`) configures the operator that manages the **service certificate controllers** in OpenShift. These controllers handle automatic TLS certificate generation and injection for services within the cluster. ServiceCA is a cluster-scoped, Compatibility Level 1 (stable) API resource.

## Key Concepts

- **ServiceCA** is an operator configuration resource that manages the service serving cert signer — the component responsible for automatically generating and rotating TLS certificates for OpenShift services.
- API Group: `operator.openshift.io/v1`
- The `spec` field is **required**; it holds user-settable configuration.
- The `status` field holds **observed values from the cluster** and may not be overridden by users.
- `managementState` controls whether the operator actively manages the component (e.g., Managed, Unmanaged, Removed).
- `logLevel` and `operatorLogLevel` accept: `"Normal"`, `"Debug"`, `"Trace"`, `"TraceAll"` (default: `"Normal"`). `logLevel` targets the operand; `operatorLogLevel` targets the operator itself.
- `unsupportedConfigOverrides` — **not supported by Red Hat**, blocks cluster upgrades, must be removed before upgrading.
- `observedConfig` — a sparse config the controller has observed from cluster state; lives in `spec` because it is an input to the operator's reconciliation level.
- Status tracks: `conditions`, `generations` (per-resource generation tracking for reconciliation), `observedGeneration`, `readyReplicas`, and `version`.

## Commands and Syntax

**API Endpoints:**

| Endpoint | Methods |
|----------|---------|
| `/apis/operator.openshift.io/v1/servicecas` | `GET` (list), `POST` (create), `DELETE` (delete collection) |
| `/apis/operator.openshift.io/v1/servicecas/{name}` | `GET`, `PUT`, `PATCH`, `DELETE` |
| `/apis/operator.openshift.io/v1/servicecas/{name}/status` | `GET`, `PUT`, `PATCH` |

**Query parameters** on write operations:
- `dryRun=All` — process all dry-run stages without persisting
- `fieldValidation` — `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict` (fail on unknown/duplicate fields)

## Relationships

- **Service Serving Cert Signer**: ServiceCA configures the operator that runs the service cert controllers, which automatically create and inject TLS certificates into services annotated with `service.beta.openshift.io/serving-cert-secret-name`.
- **Cluster Operators**: ServiceCA is one of many operator configuration resources under `operator.openshift.io/v1` (alongside OpenShiftAPIServer, KubeAPIServer, IngressController, etc.).
- **TLS / Security**: Directly related to in-cluster TLS, service mesh security, and certificate rotation.
- **Cluster Upgrades**: Using `unsupportedConfigOverrides` blocks upgrades — ties into upgrade/lifecycle management.

## Exam-Relevant Points

- ServiceCA manages the **service serving certificate signer** — know that this is the component responsible for automatic TLS cert generation for services.
- The `unsupportedConfigOverrides` field **blocks cluster upgrades** and must be removed before upgrading.
- Valid log levels are: `Normal`, `Debug`, `Trace`, `TraceAll`.
- `managementState` controls operator behavior (Managed/Unmanaged/Removed).
- The `status.conditions` array uses standard `OperatorCondition` fields (`type`, `status`, `reason`, `message`, `lastTransitionTime`).
- `status.generations[]` tracks generation per resource (group, resource, namespace, name, lastGeneration, hash) for reconciliation decisions.
- Compatibility Level 1: stable for minimum 12 months or 3 minor releases.

