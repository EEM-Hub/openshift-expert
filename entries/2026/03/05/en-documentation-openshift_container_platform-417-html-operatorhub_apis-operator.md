---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis/operatorgroup-operators-coreos-com-v1
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis-operator.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:18



## Overview

The OperatorGroup resource (`operators.coreos.com/v1`) is the unit of multitenancy for OLM-managed operators in OpenShift. It constrains which namespaces an operator installed in its namespace can watch and manage, defining the operator's target namespace scope.

## Key Concepts

- **OperatorGroup** defines the set of target namespaces where an operator's custom resources can be observed and acted upon
- **Target namespaces** can be specified explicitly via `targetNamespaces` array or dynamically via a label `selector`; if `targetNamespaces` is set, `selector` is ignored
- **serviceAccountName** allows an admin to specify a custom service account for deploying operators within the group
- **staticProvidedAPIs** (`boolean`) prevents OLM from updating the OperatorGroup's `providedAPIs` annotation when set to true
- **UpgradeStrategy** controls how CSVs transition between lifecycle phases:
  - `Default` — CSVs can only move to `Replacing` from `Succeeded` (failed installs/upgrades block progression)
  - `TechPreviewUnsafeFailForward` — CSVs can move to `Replacing` from `Succeeded` **or** `Failed`; OLM also generates new InstallPlans when a subscription references a failed InstallPlan and the catalog has been updated. **WARNING: unsafe, risk of data loss**
- Status tracks `namespaces` (resolved target set), `lastUpdated` timestamp, `conditions`, and `serviceAccountRef`

## Commands and Syntax

```yaml
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: my-group
  namespace: my-namespace
spec:
  targetNamespaces:
    - namespace-a
    - namespace-b
  # OR use selector (ignored if targetNamespaces is set):
  selector:
    matchLabels:
      env: production
    matchExpressions:
      - key: tier
        operator: In
        values: ["frontend"]
  serviceAccountName: my-operator-sa
  upgradeStrategy: Default
```

**API endpoints:**
- `GET /apis/operators.coreos.com/v1/operatorgroups` — list all across cluster
- `POST /apis/operators.coreos.com/v1/namespaces/{ns}/operatorgroups` — create
- `GET/PUT/PATCH/DELETE /apis/operators.coreos.com/v1/namespaces/{ns}/operatorgroups/{name}` — CRUD on specific resource
- `.../operatorgroups/{name}/status` — read/update status subresource

## Relationships

- **OLM (Operator Lifecycle Manager)** — OperatorGroups are a core OLM concept governing operator multitenancy
- **ClusterServiceVersion (CSV)** — OperatorGroup's upgrade strategy directly affects CSV lifecycle transitions
- **InstallPlan** — the `TechPreviewUnsafeFailForward` strategy triggers new InstallPlan generation on catalog updates
- **Subscription** — references InstallPlans; interacts with OperatorGroup upgrade strategy
- **Namespaces** — OperatorGroup defines which namespaces an operator can target
- **Label Selectors** — standard Kubernetes `matchLabels`/`matchExpressions` used for dynamic namespace targeting

## Exam-Relevant Points

- An OperatorGroup is **required** in a namespace before OLM can install operators there — it's the unit of multitenancy
- `targetNamespaces` takes precedence over `selector` — if both are set, selector is ignored
- The `Default` upgrade strategy blocks operator upgrades when a prior install/upgrade has failed; `TechPreviewUnsafeFailForward` allows progression past failures
- Only **one OperatorGroup should exist per namespace** (multiple OperatorGroups cause conflicts)
- The API group is `operators.coreos.com/v1`
- `serviceAccountName` controls the identity used to deploy operators, relevant for least-privilege configurations
- Status field `namespaces` shows the resolved set of target namespaces the OperatorGroup is currently watching

