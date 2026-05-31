---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/pipelines
source: sources/en-documentation-openshift_container_platform-417-html-pipelines.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:24

## Overview
OpenShift Pipelines is the cloud-native CI/CD solution for OpenShift Container Platform, built on Tekton and Kubernetes resources. It automates deployments across multiple platforms by abstracting away underlying implementation details.

## Key Concepts
- **OpenShift Pipelines** is based on **Tekton**, the Kubernetes-native CI/CD framework
- It is a **cloud-native** CI/CD solution — runs as Kubernetes resources, not as a traditional CI server
- Provides both **continuous integration (CI)** and **continuous delivery (CD)** capabilities
- Abstracts away underlying implementation details, enabling **multi-platform deployment**
- Uses **Tekton building blocks** (Tasks, Pipelines, PipelineRuns, etc.) as its core primitives
- Pipelines are defined as **Kubernetes custom resources**, making them portable and declarative

## Commands and Syntax
_(This is the section landing page; no specific commands are documented here.)_

## Relationships
- **Tekton**: The upstream open-source project that OpenShift Pipelines is built on
- **Kubernetes resources**: Pipelines are expressed as CRDs, tying into the standard Kubernetes resource model
- **CI/CD**: Replaces or complements traditional CI/CD tools (Jenkins, etc.) with a Kubernetes-native approach
- **Builds**: Related to but distinct from OpenShift Builds — Pipelines orchestrate multi-step workflows, not just image builds
- **GitOps**: Often used alongside OpenShift GitOps (Argo CD) for a complete CI/CD workflow

## Exam-Relevant Points
- OpenShift Pipelines is based on **Tekton** (not Jenkins, though Jenkins is also available)
- Pipelines are **Kubernetes-native** — defined as custom resources, not external server configurations
- Key distinction: Pipelines is for **CI/CD automation**, while Builds focuses on **container image creation**
- Pipelines supports **multi-platform deployments** through abstraction of implementation details

