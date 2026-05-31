---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/gitops/about-redhat-openshift-gitops
source: sources/en-documentation-openshift_container_platform-417-html-gitops-about-redhat-opens.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:18



## Overview
Red Hat OpenShift GitOps is an Operator built on Argo CD that provides declarative GitOps workflows for managing Kubernetes-based infrastructure and applications across multicluster OpenShift and Kubernetes environments.

## Key Concepts
- **OpenShift GitOps** is an **Operator** — installed and managed via OLM on OpenShift
- Uses **Argo CD** as the underlying declarative GitOps engine
- Enables **multicluster** management of OpenShift and Kubernetes infrastructure
- Provides consistent configuration and deployment across **clusters and development lifecycles**
- Based on the **open source Argo CD project** with additional enterprise features:
  - Automation and integration with OpenShift Container Platform
  - Red Hat enterprise support, QA, and security focus
- GitOps releases on a **different cadence** from OpenShift Container Platform itself
- Documentation is maintained as a **separate documentation set** from core OCP docs

## Commands and Syntax
No specific commands or configuration syntax provided on this page — it is an introductory/about page.

## Relationships
- **Argo CD**: The upstream open-source project that OpenShift GitOps is built on
- **Operators / OLM**: OpenShift GitOps is delivered as an Operator
- **Multicluster management**: Relates to ACM (Advanced Cluster Management) and fleet management topics
- **CI/CD pipelines**: GitOps is the "CD" complement to OpenShift Pipelines (Tekton) for "CI"
- **Declarative configuration**: Ties into Kubernetes-native declarative resource management via Git

## Exam-Relevant Points
- OpenShift GitOps **is an Operator** (not a standalone tool) — expect questions about installation via OperatorHub
- The engine underneath is **Argo CD** — know this mapping
- Purpose: **declarative, Git-driven** configuration and deployment
- Supports **multicluster** scenarios
- Separate release cadence from OCP — version compatibility may be tested
- Distinguishing feature vs upstream Argo CD: enterprise support, OCP integration, security focus

