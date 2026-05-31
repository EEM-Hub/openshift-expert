---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/authentication-operator-openshift-io-v1
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-authenticat.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:03



## Overview

The Authentication resource (`operator.openshift.io/v1`) is an Operator API that configures the authentication operator in OpenShift Container Platform. It is a cluster-scoped, stable (Compatibility Level 1) resource that manages the OAuth API server and authentication-related components. The operator watches this resource to determine how to configure and manage authentication services.

## Key Concepts

- **API Group/Version**: `operator.openshift.io/v1` — this is the *operator* configuration resource, distinct from `config.openshift.io/v1` Authentication which holds cluster-level auth config (identity providers, etc.)
- **Compatibility Level 1**: Stable within a major release for a minimum of 12 months or 3 minor releases
- **Required field**: `spec` is the only required top-level field
- **logLevel** values: `Normal` (default), `Debug`, `Trace`, `TraceAll` — controls operand logging verbosity
- **operatorLogLevel**: Same valid values as `logLevel`, but controls the operator's own logging (not operands)
- **managementState**: Controls whether and how the operator manages the component (e.g., `Managed`, `Unmanaged`, `Removed`)
- **unsupportedConfigOverrides**: Overrides final operator-computed config; **unsupported by Red Hat**, blocks cluster upgrades, must be removed before upgrading
- **observedConfig**: Sparse config the controller has observed from cluster state; lives in `.spec` because it's input to the operator
- **oauthAPIServer status**: Tracks `latestAvailableRevision` used as suffix for revisioned secrets (e.g., encryption-config); new revisions trigger pod redeployments
- **generations[]**: Tracks generation per resource for forced-update decisions, keyed by group/resource/namespace/name

## Commands and Syntax

**API Endpoints:**
```
# Collection operations
GET    /apis/operator.openshift.io/v1/authentications          # list
POST   /apis/operator.openshift.io/v1/authentications          # create
DELETE /apis/operator.openshift.io/v1/authentications          # delete collection

# Named resource operations
GET    /apis/operator.openshift.io/v1/authentications/{name}
PUT    /apis/operator.openshift.io/v1/authentications/{name}
PATCH  /apis/operator.openshift.io/v1/authentications/{name}
DELETE /apis/operator.openshift.io/v1/authentications/{name}

# Status subresource
GET    /apis/operator.openshift.io/v1/authentications/{name}/status
PUT    /apis/operator.openshift.io/v1/authentications/{name}/status
PATCH  /apis/operator.openshift.io/v1/authentications/{name}/status
```

**CLI equivalent:**
```bash
oc get authentication.operator.openshift.io cluster -o yaml
oc edit authentication.operator.openshift.io cluster
```

**fieldValidation parameter** (POST/PUT/PATCH): `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict`

## Relationships

- **Authentication Operator** manages the **OAuth API server** — the `oauthAPIServer` status field tracks its revision-based deployments
- Related to `config.openshift.io/v1 OAuth` (configures identity providers, token settings) and `config.openshift.io/v1 Authentication` (cluster-wide auth type, webhook config)
- Part of the broader **operator.openshift.io** API group alongside other operator configs (Console, DNS, Ingress, Network, etc.)
- **Conditions** follow standard Kubernetes operator condition patterns (`type`, `status`, `reason`, `message`, `lastTransitionTime`)
- The operator's `observedConfig` pattern is shared across all OpenShift library-go based operators

## Exam-Relevant Points

- The operator resource is at `operator.openshift.io/v1`, **not** `config.openshift.io/v1` — know the distinction between operator-level and cluster config-level Authentication resources
- **unsupportedConfigOverrides blocks cluster upgrades** — must be removed before upgrading
- Default logLevel is `Normal`; valid values are `Normal`, `Debug`, `Trace`, `TraceAll`
- **managementState** controls operator behavior: setting to `Unmanaged` stops the operator from reconciling
- The OAuth API server uses **revision-based deployments** tracked by `latestAvailableRevision`
- Standard operator status fields: `conditions`, `observedGeneration`, `readyReplicas`, `version`

