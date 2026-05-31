---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/operator_apis
source: sources/en-documentation-openshift_container_platform-421-html-operator_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:52

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Operator APIs reference guide. It serves as an index to detailed specifications for all Operator API objects available in OpenShift. The page itself contains no substantive technical content — it is a navigational entry point.

## Key Concepts
- **Operator APIs** are the API objects that back OpenShift Operators — custom resources and their specifications that Operators watch and reconcile.
- OpenShift distinguishes Operator APIs from core Kubernetes APIs, platform APIs (like Build, Route), and other API groups.
- The reference covers OCP 4.21 and is maintained by the Red Hat OpenShift Documentation Team.
- Available in multi-page, single-page, and PDF formats.

## Commands and Syntax
None provided on this page (it is a reference index, not a procedural guide).

## Relationships
- **Operators** — Operator APIs define the custom resources that Operators manage (e.g., `EtcdCluster`, `IngressController`, `Authentication`).
- **OLM (Operator Lifecycle Manager)** — manages the lifecycle of Operators that expose these APIs.
- **CRDs (CustomResourceDefinitions)** — Operator APIs are implemented as CRDs registered in the cluster.
- **Cluster API groups** — Operator APIs sit alongside other API groups like `config.openshift.io`, `build.openshift.io`, `route.openshift.io`.

## Exam-Relevant Points
- Know that OpenShift has a distinct set of **Operator-managed API objects** beyond core Kubernetes APIs.
- Understand the difference between an Operator's API (the CRD/CR it manages) and the Operator itself (the controller).
- The Operator APIs reference is version-specific — API objects can change between OCP versions (coverage spans 3.x through 4.21).

