---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/operatorhub_apis
source: sources/en-documentation-openshift_container_platform-421-html-operatorhub_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:52

## Overview
This is the landing page for the OperatorHub APIs reference in OpenShift Container Platform 4.21. It serves as an index to the API objects used by OperatorHub, which is the mechanism for discovering, installing, and managing Operators in an OpenShift cluster.

## Key Concepts
- **OperatorHub APIs** are a set of API objects that power the OperatorHub feature in OpenShift Container Platform.
- These are distinct from core Kubernetes APIs — they are OpenShift-specific custom resource definitions (CRDs) related to the Operator Lifecycle Manager (OLM) ecosystem.
- Key API objects typically covered under OperatorHub APIs include:
  - **CatalogSource** — defines a source of Operators (e.g., a container image containing an operator index)
  - **Subscription** — declares intent to install an Operator and keep it updated
  - **InstallPlan** — tracks the resources needed to install or upgrade an Operator
  - **ClusterServiceVersion (CSV)** — describes a particular version of an Operator, its requirements, and capabilities
  - **OperatorGroup** — defines the namespace scope for Operator installations
  - **OperatorCondition** — allows communication between OLM and Operators about status

## Commands and Syntax
```bash
# List OperatorHub-related API resources
oc api-resources | grep operators.coreos.com

# Inspect CatalogSources
oc get catalogsources -n openshift-marketplace

# View Subscriptions
oc get subscriptions -A

# Check InstallPlans
oc get installplans -n <namespace>

# Inspect a ClusterServiceVersion
oc get csv -n <namespace>
oc describe csv <csv-name> -n <namespace>
```

## Relationships
- **Operator Lifecycle Manager (OLM)** — OperatorHub APIs are the API surface that OLM uses to manage Operator lifecycle.
- **openshift-marketplace namespace** — default CatalogSources (Red Hat Operators, Certified Operators, Community Operators) live here.
- **OperatorHub console** — the web console's OperatorHub UI is a frontend for these APIs.
- **OLM v1 / Operator Controller** — in newer OCP versions, OLM is being rearchitected; these APIs may evolve.

## Exam-Relevant Points
- Know the relationship between **CatalogSource → Subscription → InstallPlan → CSV** as the Operator installation pipeline.
- **OperatorGroups** control which namespaces an Operator can watch (AllNamespaces, OwnNamespace, or a specific set).
- The default CatalogSources in `openshift-marketplace` are: `redhat-operators`, `certified-operators`, `community-operators`, and `redhat-marketplace`.
- A **Subscription** specifies the channel, source, and approval strategy (Automatic vs Manual) for Operator updates.
- **InstallPlan** approval strategy determines whether upgrades are applied automatically or require admin approval.

