---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/builds_using_buildconfig
source: sources/en-documentation-openshift_container_platform-421-html-builds_using_buildconfig.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:36

## Overview
This is the top-level landing page for the "Builds using BuildConfig" section of OpenShift Container Platform 4.21 documentation. It serves as an index for the BuildConfig-based build system, which is the original OpenShift build mechanism (distinct from the newer Builds for Red Hat OpenShift based on Shipwright/Tekton).

## Key Concepts
- **BuildConfig** is the OpenShift-native build primitive that defines how source code is transformed into container images
- This section covers "Builds using BuildConfig" — the legacy/traditional build system built into OpenShift since early versions
- Available across a wide range of OCP versions (3.x through 4.21), indicating long-term stability
- The title distinction "Builds using BuildConfig" implies there are other build approaches in OCP (e.g., Shipwright-based Builds)

## Commands and Syntax
No commands or configuration syntax are present on this landing page — they reside in the sub-pages.

## Relationships
- **BuildConfig vs. Builds (Shipwright)**: OCP 4.x has two build systems; this covers the traditional one using `BuildConfig` resources
- **Related topics** (expected sub-pages): Build strategies (Source, Docker, Custom, Pipeline), build inputs, build output, build triggers, build hooks, build environment variables
- Connects to **ImageStreams** (build outputs/inputs), **Source-to-Image (S2I)**, **Webhooks**, and **CI/CD pipelines**

## Exam-Relevant Points
- Know that "Builds using BuildConfig" refers to the **traditional OpenShift build system**, not the newer Shipwright-based approach
- BuildConfig is a **first-class OpenShift API resource** (not present in upstream Kubernetes)
- This build system has been available since OpenShift 3.x and remains supported through 4.21

