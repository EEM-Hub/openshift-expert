---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operatorhub_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-operatorhub_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:17

## Overview
This is the landing page for the OperatorHub APIs reference in OpenShift Container Platform 4.17. It serves as an index to the API objects related to OperatorHub, which is OpenShift's integrated marketplace for discovering and installing Operators. The page itself contains no substantive technical content beyond framing the reference guide.

## Key Concepts
- **OperatorHub** is a component of OpenShift that provides a catalog-based interface for discovering, installing, and managing Operators.
- **OperatorHub APIs** are the Kubernetes custom resource definitions (CRDs) that back the OperatorHub functionality — they define how operator catalogs, subscriptions, and installations are represented as API objects.
- Key API objects in this family typically include:
  - **CatalogSource** — defines a source of operator packages (e.g., an index image)
  - **Subscription** — declares intent to install/update an operator from a catalog
  - **InstallPlan** — represents the resolved set of resources to install
  - **ClusterServiceVersion (CSV)** — describes a particular version of an operator and its requirements
  - **OperatorGroup** — controls which namespaces an operator watches
  - **OperatorCondition** — communicates operator health/status back to OLM

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The detailed API specs are in sub-pages.

## Relationships
- **Operator Lifecycle Manager (OLM)** — OperatorHub APIs are managed by OLM, which handles operator installation, upgrades, and lifecycle.
- **Cluster Operators** — some OperatorHub-installed operators extend or configure cluster-level functionality.
- **Image registries** — CatalogSources reference container images (index images) that contain operator metadata.
- **RBAC / OperatorGroups** — OperatorGroups control the RBAC and namespace targeting for installed operators.

## Exam-Relevant Points
- Know the distinction between the core OperatorHub API objects: **CatalogSource**, **Subscription**, **InstallPlan**, **CSV**, and **OperatorGroup**.
- Understand that OperatorHub APIs are CRDs managed by OLM, not built-in Kubernetes resources.
- A **Subscription** triggers OLM to resolve and create an **InstallPlan**, which when approved installs the **CSV**.
- **CatalogSources** can be of type `grpc` (index image) or `configmap`.
- These APIs live under the `operators.coreos.com` API group.

