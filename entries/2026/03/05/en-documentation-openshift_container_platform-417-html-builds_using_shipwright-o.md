---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/builds_using_shipwright/overview-openshift-builds
source: sources/en-documentation-openshift_container_platform-417-html-builds_using_shipwright-o.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:38

## Overview
Builds (based on the Shipwright project) is an extensible, Kubernetes-native build framework for building container images on OpenShift Container Platform clusters. It supports building from source code and Dockerfiles using tools like Source-to-Image (S2I) and Buildah, and integrates with the OpenShift web console's Developer perspective.

## Key Concepts
- **Builds** is based on the upstream **Shipwright** project (shipwright.io)
- Provides a **standard Kubernetes-native API** for container image builds
- Supports two built-in build strategies: **Source-to-Image (S2I)** and **Buildah**
- Extensible — users can define **custom build strategies** beyond S2I and Buildah
- Can build from **source code** (including local directories) and **Dockerfiles**
- Builds releases on a **different cadence** from OpenShift Container Platform itself
- Builds documentation has been separated into its own documentation set at `docs.redhat.com/en/documentation/builds_for_red_hat_openshift`

## Commands and Syntax
- **Shipwright CLI** is used for:
  - Creating builds
  - Viewing build run logs
  - Managing builds on the cluster
- No specific CLI syntax provided on this overview page

## Relationships
- **Shipwright** — upstream open-source project that Builds is based on
- **Source-to-Image (S2I)** — one of the supported build strategies (also used in the legacy OpenShift Build system)
- **Buildah** — another supported build strategy for Dockerfile-based builds
- **Developer perspective (web console)** — integrated UI experience for managing builds
- **OpenShift Builds (legacy)** — the older build system; Shipwright-based Builds is the newer, extensible alternative
- Documented separately from core OCP docs due to independent release cadence

## Exam-Relevant Points
- Builds is based on **Shipwright**, not the legacy OpenShift build system
- It uses a **Kubernetes-native API** (not OpenShift-proprietary resources)
- Three strategy types to remember: **S2I**, **Buildah**, and **custom**
- Builds can execute from **local directory** source code, not just remote repositories
- Builds has its **own release cadence**, independent of OCP versions
- The Shipwright CLI is distinct from `oc` for build management

