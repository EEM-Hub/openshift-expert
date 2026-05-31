---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/pipelines/index
source: sources/en-documentation-openshift_container_platform-417-html-pipelines-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:24

## Overview
OpenShift Pipelines is a cloud-native CI/CD solution for OpenShift Container Platform, built on Kubernetes resources. It uses Tekton as its underlying engine to automate deployments across multiple platforms, abstracting away implementation details.

## Key Concepts
- **OpenShift Pipelines** is Red Hat's distribution of **Tekton** integrated into OpenShift
- It is a **Kubernetes-native CI/CD** solution — pipelines are defined as Kubernetes custom resources, not external server configurations
- Pipelines abstracts away underlying deployment implementation details, enabling **multi-platform deployment automation**
- This is a **cloud-native** approach to CI/CD, contrasting with traditional CI servers (e.g., Jenkins) that run as standalone applications

## Commands and Syntax
_(This is a landing page; no specific commands or syntax are provided.)_

## Relationships
- **Tekton**: The upstream open-source project that OpenShift Pipelines is built on; Tekton provides the building blocks (Tasks, Pipelines, PipelineRuns, etc.)
- **Kubernetes Resources**: Pipelines are defined and managed as CRDs, integrating with the standard Kubernetes API
- **OpenShift CI/CD ecosystem**: Pipelines is one of several CI/CD options in OpenShift (alongside Jenkins, GitOps/ArgoCD)
- **Operator-based installation**: OpenShift Pipelines is typically installed via the OpenShift Pipelines Operator from OperatorHub

## Exam-Relevant Points
- OpenShift Pipelines is based on **Tekton**, not Jenkins (though Jenkins is also available on OpenShift)
- Pipelines are **Kubernetes-native** — they run as Kubernetes resources, not as processes on a separate CI server
- The key differentiator is that pipelines are defined **declaratively as custom resources** and are portable across Kubernetes clusters
- OpenShift Pipelines provides CI/CD that is **serverless** in nature — pipeline runs are ephemeral and do not require a persistent CI server

