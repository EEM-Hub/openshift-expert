---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/gitops
source: sources/en-documentation-openshift_container_platform-417-html-gitops.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:18

## Overview
OpenShift GitOps is an Operator built on Argo CD that provides declarative continuous deployment for cloud-native applications. It enables GitOps workflows across multicluster OpenShift and Kubernetes environments, allowing administrators to consistently configure and deploy infrastructure and applications across clusters and development lifecycles.

## Key Concepts
- **OpenShift GitOps** is an Operator (installed via OLM) that uses **Argo CD** as its declarative GitOps engine
- GitOps is a declarative approach to continuous deployment — desired state is stored in Git, and an agent reconciles the live cluster to match
- Supports **multicluster** OpenShift and Kubernetes infrastructure management
- Targets both infrastructure configuration and application deployment
- Operates across multiple development lifecycles (dev, staging, production)

## Commands and Syntax
This is a landing/overview page; no specific commands are listed. The Operator is installed via the OpenShift GitOps Operator in OperatorHub.

## Relationships
- **Argo CD**: The underlying GitOps engine that OpenShift GitOps wraps and integrates
- **Operators / OLM**: OpenShift GitOps is delivered as an Operator
- **Multicluster management**: Relates to ACM (Advanced Cluster Management) and fleet-wide configuration
- **CI/CD pipelines**: GitOps handles the CD side; pairs with OpenShift Pipelines (Tekton) for CI
- **Kubernetes resources**: GitOps reconciles any Kubernetes-native or custom resource stored in Git

## Exam-Relevant Points
- OpenShift GitOps uses **Argo CD** — know this mapping
- GitOps is **declarative** — the desired state lives in a Git repository, not in imperative scripts
- The Operator enables **consistent configuration across multiple clusters**
- OpenShift GitOps is an **Operator**, installed from OperatorHub
- Distinction: OpenShift Pipelines = CI (Tekton); OpenShift GitOps = CD (Argo CD)

