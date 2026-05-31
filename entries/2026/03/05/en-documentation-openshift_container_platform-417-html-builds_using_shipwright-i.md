---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/builds_using_shipwright/index
source: sources/en-documentation-openshift_container_platform-417-html-builds_using_shipwright-i.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:38

## Overview
Builds using Shipwright is an extensible build framework based on the Shipwright project for building container images on an OpenShift Container Platform cluster. It supports building container images from source code and Dockerfiles using tools such as Source-to-Image (S2I) and Buildah.

## Key Concepts
- **Shipwright** — An open-source, extensible build framework that OpenShift integrates as "Builds"
- Supports building container images from **source code** and **Dockerfiles**
- Integrates with existing image build tools: **Source-to-Image (S2I)** and **Buildah**
- Runs builds directly on the OpenShift cluster
- This is distinct from the legacy OpenShift Builds (BuildConfig-based); Shipwright represents the newer, extensible approach

## Commands and Syntax
Not provided on this landing page — detailed commands and configuration are in sub-pages.

## Relationships
- **Source-to-Image (S2I)** — One of the supported build strategies within the Shipwright framework
- **Buildah** — Another supported build tool for Dockerfile-based builds
- **OpenShift Builds (legacy)** — The older BuildConfig/Build API; Shipwright is the next-generation replacement
- **Container images** — The output artifact of Shipwright builds
- **Image registries** — Destination for built images (internal or external)

## Exam-Relevant Points
- Shipwright is the foundation for the extensible builds framework in OpenShift 4.17
- It supports **two primary build tools**: S2I and Buildah
- It can build from **two input types**: source code and Dockerfiles
- Shipwright builds run **on-cluster** (not externally)
- Know the distinction between legacy OpenShift Builds (BuildConfig) and the newer Shipwright-based Builds

