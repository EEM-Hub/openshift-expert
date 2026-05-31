---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:19

## Overview
This is the reference landing page for OperatorHub API objects in OpenShift Container Platform 4.17. It serves as an index to the detailed API specifications for resources that power the OperatorHub — the in-cluster marketplace for discovering and installing Operators.

## Key Concepts
- **OperatorHub APIs** are the Custom Resource Definitions (CRDs) that back the OperatorHub functionality in OpenShift.
- Key API objects in this group typically include:
  - **CatalogSource** — defines a source of Operators (e.g., a container image hosting an operator index)
  - **Subscription** — declares intent to install/upgrade an Operator from a CatalogSource
  - **InstallPlan** — represents the calculated list of resources to create for an Operator install/upgrade
  - **ClusterServiceVersion (CSV)** — describes a running Operator version, its requirements, and capabilities
  - **OperatorGroup** — defines the namespace scope for Operator installations
  - **OperatorCondition** — allows communication between OLM and Operators about status
- These APIs are managed by the **Operator Lifecycle Manager (OLM)**, which is installed by default on OpenShift.

## Commands and Syntax
```bash
# List CatalogSources
oc get catalogsources -n openshift-marketplace

# View Subscriptions
oc get subscriptions -A

# Check InstallPlans
oc get installplans -n <namespace>

# Inspect a ClusterServiceVersion
oc get csv -n <namespace>
oc describe csv <csv-name> -n <namespace>

# View OperatorGroups
oc get operatorgroups -n <namespace>
```

## Relationships
- **OLM** — the controller that reconciles these API objects
- **OperatorHub** (web console) — the UI that surfaces CatalogSource content to users
- **Marketplace Operator** — manages default CatalogSources (redhat-operators, certified-operators, community-operators)
- **Operator SDK** — used to build Operators that produce CSVs
- **RBAC / Namespaces** — OperatorGroups control which namespaces an Operator can watch

## Exam-Relevant Points
- A **Subscription** ties an Operator to a specific channel and CatalogSource, controlling update policy (Automatic vs Manual).
- **InstallPlans** must be approved (manually or automatically) before an Operator installs or upgrades.
- The default CatalogSources live in the `openshift-marketplace` namespace.
- **OperatorGroups** define the set of target namespaces; a namespace can have only **one** OperatorGroup.
- A CSV in `Succeeded` phase means the Operator is installed and running.
- Disabling default CatalogSources is done by editing the `OperatorHub` cluster resource (`spec.disableAllDefaultSources: true`).

