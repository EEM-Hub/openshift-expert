---
source_url: https://docs.redhat.com/en/documentation/builds_for_red_hat_openshift/1.7
source: sources/en-documentation-builds_for_red_hat_openshift-17.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:11



## Overview

Builds for Red Hat OpenShift is a standalone product (version 1.7) that provides build capabilities for OpenShift. This is the top-level documentation landing page, serving as a table of contents for the product's documentation set covering installation, configuration, usage, shared resources, authentication, observability, and lifecycle management.

## Key Concepts

- **Builds for Red Hat OpenShift** is a distinct product from OpenShift's built-in build system (BuildConfig/Build APIs) — it is separately installed, configured, and uninstalled via an operator.
- The product is versioned independently (1.0 through 1.7), indicating it follows its own release cadence apart from OpenShift platform versions.
- **Shared Resources CSI Driver** is a component that integrates with Builds, enabling shared resources to be mounted into build pods.
- The product has its own **authentication model** for runtime operations, separate from but building on OpenShift's auth.
- **Build controller observability** is a first-class concern with dedicated documentation, suggesting metrics/monitoring integration.

## Commands and Syntax

No specific commands on this landing page. The documentation sections map to operator lifecycle phases:

1. **Install** — Deploy the Builds operator
2. **Configure** — Set up build environments and defaults
3. **Work with Builds** — Create and manage build workloads
4. **Work with Shared Resources** — Configure CSI-based shared resources
5. **Uninstall** — Remove the operator cleanly

## Relationships

- **Shipwright** — Builds for Red Hat OpenShift is the Red Hat productized version of the upstream Shipwright project.
- **Tekton/OpenShift Pipelines** — Builds for Red Hat OpenShift uses Tekton TaskRuns under the hood to execute builds.
- **OpenShift BuildConfig (legacy)** — This is the modern replacement/alternative to the built-in OpenShift build system (S2I, Docker, Custom strategies).
- **Shared Resources CSI Driver** — A separate but tightly coupled component for injecting shared secrets/ConfigMaps into builds.
- **OLM (Operator Lifecycle Manager)** — The product is installed and managed as an operator.

## Exam-Relevant Points

- Builds for Red Hat OpenShift is a **separately installable operator**, not part of the default OpenShift installation.
- It is distinct from the legacy OpenShift `Build`/`BuildConfig` API — know the difference.
- The documentation structure reveals the product's key components: the build controller, shared resources CSI driver, and authentication layer.
- Shared Resources CSI Driver is documented as its own section, indicating it may be tested as a separate concept.
- The product supports **observability** features for the build controller (likely Prometheus metrics).

