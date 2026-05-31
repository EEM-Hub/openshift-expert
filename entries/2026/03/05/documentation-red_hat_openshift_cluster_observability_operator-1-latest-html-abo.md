---
source_url: https://docs.redhat.com/documentation/red_hat_openshift_cluster_observability_operator/1-latest/html/about_red_hat_openshift_cluster_observability_operator/index
source: sources/documentation-red_hat_openshift_cluster_observability_operator-1-latest-html-abo.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:11



## Overview
The Red Hat OpenShift Cluster Observability Operator (COO) is an operator that provides observability features for OpenShift clusters. This page serves as the introductory landing page for the COO documentation (version 1-latest), covering its purpose and linking to release notes and support information.

## Key Concepts
- **Cluster Observability Operator (COO)** is a dedicated operator for cluster-level observability in OpenShift
- It is a separate product/operator from the built-in monitoring stack (which uses the Cluster Monitoring Operator)
- Versioned as "1-latest," indicating it is an independently released component outside the core OpenShift release cycle
- Maintained by Red Hat as an officially supported operator

## Commands and Syntax
No commands or configuration syntax are provided on this introductory page.

## Relationships
- **Cluster Monitoring Operator (CMO)**: The built-in OpenShift monitoring stack; COO is a complementary/alternative observability solution
- **OperatorHub / OLM**: COO is installed via the Operator Lifecycle Manager as an optional operator
- **Observability stack components**: COO likely integrates with or manages Prometheus, Alertmanager, and other observability tooling
- **OpenShift platform**: Runs on top of OpenShift Container Platform and provides cluster-wide observability

## Exam-Relevant Points
- The Cluster Observability Operator is a **separate operator** from the default Cluster Monitoring Operator
- COO is an **optional, installable operator** — not part of the default OpenShift installation
- Know the distinction between COO (newer, dedicated observability operator) and the built-in monitoring stack
- COO has its own independent versioning ("1-latest") separate from the OpenShift platform version

