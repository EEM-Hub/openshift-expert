---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/builds_using_shipwright
source: sources/en-documentation-openshift_container_platform-417-html-builds_using_shipwright.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:38

## Overview
Builds using Shipwright is an extensible build framework based on the Shipwright project for building container images on OpenShift Container Platform clusters. It supports building container images from source code and Dockerfiles using image build tools such as Source-to-Image (S2I) and Buildah.

## Key Concepts
- **Shipwright** is the upstream open-source project that OpenShift Builds is based on
- It is an **extensible build framework** — designed to support multiple build strategies
- Supported build tools include **Source-to-Image (S2I)** and **Buildah**
- Input sources: **source code** and **Dockerfiles**
- Output: **container images**
- Runs builds **on-cluster** (within the OpenShift environment)

## Commands and Syntax
_(This landing page does not include specific commands — detailed procedures are in sub-pages.)_

## Relationships
- **Source-to-Image (S2I)**: One of the supported build strategies within Shipwright
- **Buildah**: Another supported build tool for image construction
- **OpenShift Builds (legacy)**: Shipwright-based Builds is the newer/extensible alternative to the traditional OpenShift Build system (BuildConfigs)
- **OpenShift Container Platform 4.17**: Available in this version
- **Container images**: The output artifact produced by Shipwright builds
- **Dockerfiles**: One of the supported input formats

## Exam-Relevant Points
- Shipwright Builds is **distinct from the legacy OpenShift Build system** (BuildConfigs/`oc start-build`)
- It supports **two key build tools**: S2I and Buildah
- It is described as **extensible**, meaning additional build strategies can be added
- Builds run **on the OpenShift cluster itself**, not externally
- Shipwright is the **upstream project name**; "Builds" is how it is branded in OpenShift

