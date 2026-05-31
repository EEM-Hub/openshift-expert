---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/cicd_overview/ci-cd-overview
source: sources/en-documentation-openshift_container_platform-417-html-cicd_overview-ci-cd-overv.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:38

## Overview
OpenShift Container Platform provides four CI/CD solutions for automating application delivery through DevOps practices: OpenShift Builds, OpenShift Pipelines, OpenShift GitOps, and Jenkins. Each addresses different aspects of continuous integration and continuous delivery on Kubernetes.

## Key Concepts
- **OpenShift Builds** — Two approaches to building container images:
  - **Shipwright-based builds** — extensible build framework; supports S2I and Buildah for building images from source code and Dockerfiles
  - **BuildConfig objects** — declarative YAML-based build process that creates a runnable image and pushes it to a registry; supports Docker, S2I, or custom build strategies
- **OpenShift Pipelines** — Kubernetes-native CI/CD framework based on Tekton; each pipeline step runs in its own container; scales independently
- **OpenShift GitOps** — Operator using **Argo CD** as the declarative GitOps engine; enables GitOps workflows across multicluster OpenShift and Kubernetes infrastructure
- **Jenkins** — Traditional CI/CD tool; OpenShift provides a Jenkins image that integrates directly with the platform; deployable via Samples Operator templates or certified Helm chart

## Commands and Syntax
- No specific CLI commands on this overview page
- `BuildConfig` objects are defined in YAML and created declaratively
- Jenkins can be deployed via Samples Operator templates or Helm chart

## Relationships
- **Builds** connect to image registries (push built images), S2I, and Buildah tooling
- **Pipelines** (Tekton) is the Kubernetes-native replacement trajectory for Jenkins-based CI
- **GitOps** (Argo CD) handles the CD/deployment side, complementing Pipelines on the CI side
- **Jenkins** is the legacy CI option; still supported but OpenShift Pipelines is the strategic direction
- Shipwright builds relate to the upstream Shipwright project and the separate "Builds for Red Hat OpenShift" product documentation

## Exam-Relevant Points
- Know the four CI/CD solutions: Builds, Pipelines, GitOps, Jenkins
- OpenShift Pipelines is **Kubernetes-native** and runs each step in its **own container**
- OpenShift GitOps uses **Argo CD** as its engine
- BuildConfig supports three build strategies: **Docker, S2I, and custom**
- Shipwright is the newer extensible build framework; BuildConfig is the traditional approach
- Jenkins deployment methods on OpenShift: **Samples Operator templates** or **certified Helm chart**
- GitOps enables consistent config across **multicluster** environments

