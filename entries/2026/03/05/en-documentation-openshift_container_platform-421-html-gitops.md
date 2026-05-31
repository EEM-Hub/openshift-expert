---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/gitops
source: sources/en-documentation-openshift_container_platform-421-html-gitops.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:40

## Overview
OpenShift GitOps is an Operator built on Argo CD that provides declarative, Git-based continuous deployment for cloud-native applications. It enables consistent configuration and deployment of Kubernetes-based infrastructure and applications across multiple OpenShift and Kubernetes clusters throughout development lifecycles.

## Key Concepts
- **OpenShift GitOps** is an Operator (installed via OLM) that wraps **Argo CD** as its declarative GitOps engine
- **GitOps** is a pattern where Git repositories serve as the single source of truth for both application code and infrastructure configuration
- Supports **multicluster** workflows — manage deployments across multiple OpenShift and Kubernetes clusters from a central Git source
- Targets both **infrastructure** and **application** configuration (not just app deployments)
- Covers the full **development lifecycle** — dev, staging, production environments managed declaratively

## Commands and Syntax
This is a top-level landing page; no specific commands are included. The Operator is installed via the OpenShift GitOps Operator in OperatorHub.

## Relationships
- **Argo CD**: The underlying GitOps engine that OpenShift GitOps wraps and manages
- **OLM / OperatorHub**: OpenShift GitOps is installed as an Operator
- **Multicluster management**: Relates to ACM (Advanced Cluster Management) and cluster fleet management
- **CI/CD pipelines**: GitOps handles the CD side; pairs with OpenShift Pipelines (Tekton) for CI
- **Kubernetes resources**: GitOps manages declarative manifests (Deployments, Services, ConfigMaps, etc.)

## Exam-Relevant Points
- OpenShift GitOps uses **Argo CD** as its engine — know this association
- GitOps is a **declarative** approach to continuous **deployment** (not CI — CD specifically)
- It is an **Operator**, not a built-in platform component — must be installed separately
- Supports **multicluster** OpenShift and Kubernetes infrastructure management
- Administrators use it to **consistently configure and deploy** across clusters and lifecycles

