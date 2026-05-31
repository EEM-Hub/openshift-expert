---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/pipelines
source: sources/en-documentation-openshift_container_platform-421-html-pipelines.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:53

## Overview
OpenShift Pipelines is the CI/CD solution for OpenShift Container Platform, based on Tekton. It is a cloud-native, Kubernetes-resource-based system that automates deployments across multiple platforms by abstracting away underlying implementation details.

## Key Concepts
- **OpenShift Pipelines** is OpenShift's built-in CI/CD solution
- Based on **Tekton** building blocks (upstream open-source project)
- **Cloud-native** — designed to run on Kubernetes, using Kubernetes resources (CRDs) as its primitives
- Supports **continuous integration (CI)** and **continuous delivery (CD)**
- Abstracts away underlying implementation details, enabling **multi-platform deployments**
- Available in OpenShift Container Platform 4.21 (and earlier versions)

## Commands and Syntax
This is a landing page; no specific commands or configuration syntax are provided here. Detailed procedures would be found in sub-pages covering Tasks, Pipelines, PipelineRuns, Triggers, and related Tekton CRDs.

## Relationships
- **Tekton**: The upstream open-source project that OpenShift Pipelines is built on
- **Kubernetes resources/CRDs**: Pipelines are defined as custom resources (Tasks, Pipelines, PipelineRuns, etc.)
- **OpenShift CI/CD ecosystem**: Pipelines integrates with other OpenShift components such as image streams, build configs, and GitOps (ArgoCD)
- **Operator-based installation**: OpenShift Pipelines is installed via the Red Hat OpenShift Pipelines Operator from OperatorHub

## Exam-Relevant Points
- OpenShift Pipelines is based on **Tekton**, not Jenkins (though Jenkins is also available as a legacy option)
- It is **cloud-native** and uses **Kubernetes custom resources** — not traditional VM-based CI/CD
- Key distinction: Pipelines abstracts deployment across **multiple platforms**
- Know that Pipelines is a separate component/operator, not part of the core OpenShift install by default

