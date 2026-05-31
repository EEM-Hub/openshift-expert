---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/builds_using_shipwright
source: sources/en-documentation-openshift_container_platform-421-html-builds_using_shipwright.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:36

## Overview
Shipwright is an extensible build framework integrated into OpenShift Container Platform (4.21) that enables building container images directly on an OpenShift cluster. It supports building from source code and Dockerfiles using tools like Source-to-Image (S2I) and Buildah.

## Key Concepts
- **Shipwright** — an upstream open-source project that OpenShift's "Builds" feature is based on
- **Extensible build framework** — designed to support multiple build strategies/tools, not just one
- **Supported build tools**: Source-to-Image (S2I) and Buildah
- **Build inputs**: source code and Dockerfiles
- **Output**: container images
- **Runs on-cluster** — builds execute within the OpenShift cluster itself

## Commands and Syntax
_(This landing page does not include specific commands or configuration syntax — those are in sub-pages.)_

## Relationships
- **Source-to-Image (S2I)** — one of the supported build strategies; also used by the legacy OpenShift Build system
- **Buildah** — another supported build strategy; a daemonless container image builder
- **OpenShift Builds (legacy)** — Shipwright-based Builds is the newer/extensible alternative to the built-in OpenShift Build subsystem (BuildConfigs)
- **Container images** — the output artifact consumed by Deployments, image registries, etc.

## Exam-Relevant Points
- Shipwright is the upstream project behind OpenShift's extensible "Builds" feature
- It supports both S2I and Buildah as build tools
- It can build from both source code and Dockerfiles
- Builds run on the OpenShift cluster (not externally)
- This is distinct from the legacy OpenShift Build system (BuildConfig-based builds)

