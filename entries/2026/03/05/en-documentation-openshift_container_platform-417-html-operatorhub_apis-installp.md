---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis/installplan-operators-coreos-com-v1alpha1
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis-installp.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:17

## Overview
The InstallPlan resource (`operators.coreos.com/v1alpha1`) defines the installation of a set of operators in OpenShift. It is a namespaced resource managed by OLM (Operator Lifecycle Manager) that tracks the steps required to install or upgrade operators, including resolving bundle content from catalog sources and applying resources to the cluster.

## Key Concepts
- **InstallPlan** is an OLM-managed object that orchestrates operator installation by defining a set of Application resources to be installed
- **Approval policy** (`spec.approval`): Must be either `"Automatic"` or `"Manual"` — controls whether install plans are auto-approved or require human approval
- **`spec.approved`** (boolean): Indicates whether the plan has been approved for execution
- **`spec.clusterServiceVersionNames`**: List of CSVs (operators) this install plan will install
- **Status phases** (`status.phase`): Tracks the current status of the InstallPlan as a whole
- **Status plan steps** (`status.plan[]`): Each step has a `resolving` field, a `resource` (with group/kind/name/version), and a `status` (StepStatus)
- **BundleLookups** (`status.bundleLookups`): In-progress requests to pull and unpackage operator bundle content from catalog sources
- **Attenuated service account** (`status.attenuatedServiceAccountRef`): References the service account used for scoped operator installs (least-privilege installation)
- **Status may trail actual state** — an important caveat noted in the API description

## Commands and Syntax
**API Group/Version:** `operators.coreos.com/v1alpha1`

**API Endpoints:**
| Endpoint | Methods |
|----------|---------|
| `/apis/operators.coreos.com/v1alpha1/installplans` | GET (list all) |
| `/apis/operators.coreos.com/v1alpha1/namespaces/{namespace}/installplans` | GET, POST, DELETE (collection) |
| `/apis/operators.coreos.com/v1alpha1/namespaces/{namespace}/installplans/{name}` | GET, PUT, PATCH, DELETE |
| `/apis/operators.coreos.com/v1alpha1/namespaces/{namespace}/installplans/{name}/status` | GET, PUT, PATCH |

**Required spec fields:** `approval`, `approved`, `clusterServiceVersionNames`

**Required status fields:** `catalogSources`, `phase`

**POST/PUT/PATCH support `dryRun` and `fieldValidation` parameters:**
- `fieldValidation`: `Ignore` (pre-v1.23 default), `Warn` (v1.23+ default), `Strict`

## Relationships
- **Subscription** → creates InstallPlans automatically when new operator versions are available
- **ClusterServiceVersion (CSV)** → the CSVs listed in `clusterServiceVersionNames` are what the InstallPlan resolves and installs
- **CatalogSource** → referenced via `status.bundleLookups[].catalogSourceRef` and `status.catalogSources`; provides the operator bundles
- **ServiceAccount** → `attenuatedServiceAccountRef` enables scoped/least-privilege operator installation
- **OperatorGroup** → determines the target namespaces and permissions context for the install

## Exam-Relevant Points
- InstallPlan approval must be `"Automatic"` or `"Manual"` — this is a required field and a key operational decision for operator management
- InstallPlans are **namespaced** resources (not cluster-scoped)
- The three required spec fields are `approval`, `approved`, and `clusterServiceVersionNames`
- Manual approval workflow: when `approval: Manual`, the `approved` field must be set to `true` before OLM will execute the plan
- InstallPlans are typically created automatically by Subscriptions, not manually by users
- The `attenuatedServiceAccountRef` enables **scoped operator installs** — installing operators with limited permissions rather than cluster-admin
- Status trails actual state — meaning you cannot rely on InstallPlan status alone for real-time cluster state

