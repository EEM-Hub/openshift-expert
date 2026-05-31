---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:09

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Operator API reference guide. It serves as an index to detailed specifications of all Operator API objects available in the platform. The page itself contains no substantive technical content beyond identifying the reference guide's scope.

## Key Concepts
- **Operator APIs** are the API objects that back OpenShift Operators — the custom controllers that manage cluster and application lifecycle.
- OpenShift distinguishes Operator APIs from core Kubernetes APIs and other extension APIs (Config, Machine, etc.).
- Operator API objects have detailed specifications (fields, status, conditions) documented per-resource.
- The reference spans multiple OCP versions (3.x through 4.17), indicating Operator APIs have evolved significantly across releases.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. Operator API objects are typically interacted with via:
```bash
oc get <operator-api-resource>
oc describe <operator-api-resource> <name>
oc explain <operator-api-resource>
```

## Relationships
- **Operators and OLM**: Operator APIs are managed by the Operator Lifecycle Manager and individual operator controllers.
- **Cluster Operators**: Many Operator APIs correspond to cluster operators visible via `oc get clusteroperators`.
- **CRDs**: Each Operator API is backed by a CustomResourceDefinition.
- **Config APIs**: Operator APIs often consume or reconcile Config API objects (e.g., an operator reads a cluster config and acts on it).

## Exam-Relevant Points
- Understand that Operator APIs are distinct from Config APIs, Machine APIs, and core Kubernetes APIs in OpenShift's documentation taxonomy.
- The `oc explain` command can be used to inspect Operator API object schemas directly from the cluster.
- Operators are central to OpenShift's architecture — nearly all platform components are managed by operators.
- Familiarity with key operator resources (e.g., `ClusterServiceVersion`, `Subscription`, `InstallPlan`, `CatalogSource`) is essential for the EX280/EX380 exams.

