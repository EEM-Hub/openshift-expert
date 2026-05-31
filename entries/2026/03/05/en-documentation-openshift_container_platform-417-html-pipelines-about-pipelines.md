---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/pipelines/about-pipelines
source: sources/en-documentation-openshift_container_platform-417-html-pipelines-about-pipelines.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:23



## Overview
Red Hat OpenShift Pipelines is a cloud-native CI/CD solution built on Kubernetes resources, using Tekton building blocks to automate deployments across multiple platforms. It abstracts underlying implementation details through standard Kubernetes custom resource definitions (CRDs).

## Key Concepts
- **OpenShift Pipelines** = Tekton-based CI/CD solution for OpenShift
- Built on **Kubernetes-native resources** (CRDs)
- Provides **cloud-native CI/CD** — continuous integration and continuous delivery
- **Portable** across Kubernetes distributions due to standard CRDs
- Releases on a **different cadence** from OpenShift Container Platform itself
- Has its own **separate documentation set** (not bundled with OCP docs)

## Commands and Syntax
No commands listed on this introductory page.

## Relationships
- **Tekton**: The upstream open-source project that OpenShift Pipelines is based on
- **Kubernetes CRDs**: Pipelines are defined as custom resources (Tasks, Pipelines, PipelineRuns, etc.)
- **OpenShift Container Platform**: Pipelines is an optional operator/add-on installed on OCP
- Separate release cycle from OCP — versioned and documented independently

## Exam-Relevant Points
- OpenShift Pipelines is based on **Tekton** (not Jenkins, though Jenkins is also available on OpenShift)
- It uses **Kubernetes CRDs** to define pipelines, making them portable across K8s distributions
- It is a **cloud-native** CI/CD solution (as opposed to traditional VM-based CI/CD)
- OpenShift Pipelines has its **own release cadence**, separate from OCP versions

