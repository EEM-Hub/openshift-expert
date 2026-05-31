---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/gitops/index
source: sources/en-documentation-openshift_container_platform-417-html-gitops-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:18

## Overview
OpenShift GitOps is an Operator built on Argo CD that provides declarative continuous deployment for cloud-native applications. It enables GitOps workflows across multicluster OpenShift and Kubernetes infrastructure, allowing administrators to consistently configure and deploy Kubernetes-based infrastructure and applications across clusters and development lifecycles.

## Key Concepts
- **OpenShift GitOps** is an Operator (installed via OLM) that uses **Argo CD** as its declarative GitOps engine
- Enables **GitOps workflows** — the practice of using Git repositories as the single source of truth for declarative infrastructure and application configuration
- Supports **multicluster** OpenShift and Kubernetes infrastructure management
- Focuses on **continuous deployment** (CD), not continuous integration (CI)
- Targets both **infrastructure configuration** and **application deployment**
- Works across **clusters and development lifecycles** (dev, staging, prod)

## Commands and Syntax
This is a top-level landing page; no specific commands are documented here. The Operator is installed via the OpenShift GitOps Operator in OperatorHub.

## Relationships
- **Argo CD**: The underlying GitOps engine that OpenShift GitOps wraps and integrates into OpenShift
- **Operators / OLM**: OpenShift GitOps is itself an Operator, installed and managed via Operator Lifecycle Manager
- **Multicluster management**: Relates to ACM (Advanced Cluster Management) and cluster fleet management
- **CI/CD pipelines**: Complements OpenShift Pipelines (Tekton) — Pipelines handles CI, GitOps handles CD
- **Kubernetes resource model**: GitOps reconciles desired state in Git with actual state in clusters

## Exam-Relevant Points
- OpenShift GitOps uses **Argo CD** (not Flux or other GitOps tools) as its engine
- It is an **Operator** — know that it is installed from OperatorHub
- GitOps is specifically about **declarative, continuous deployment** — Git is the source of truth
- Supports **multicluster** scenarios, not just single-cluster
- Distinction between CI (Pipelines/Tekton) and CD (GitOps/Argo CD) is a common exam topic
- Available in OpenShift Container Platform **4.17** (and other 4.x versions)

