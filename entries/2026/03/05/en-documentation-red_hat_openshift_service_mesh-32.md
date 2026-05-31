---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_service_mesh/3.2
source: sources/en-documentation-red_hat_openshift_service_mesh-32.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:43



## Overview

This is the landing/index page for Red Hat OpenShift Service Mesh 3.2 documentation. It provides navigation to all major documentation categories but contains no substantive technical content itself — it serves as a table of contents for the Service Mesh 3.2 docs.

## Key Concepts

- **OpenShift Service Mesh 3.2** is the current documented version, with versions 3.0 and 3.1 also available.
- Documentation is organized into six categories: **About**, **Installing**, **Observability** (under Integration), **Gateways**, **Updating**, and **Uninstalling**.
- Service Mesh 3.x represents a significant version line (separate from the older 2.x based on Maistra/Istio Operator).

## Commands and Syntax

None — this is a navigation index page only.

## Relationships

- **Observability**: Service Mesh integrates with OpenShift's observability stack (likely Kiali, distributed tracing, metrics).
- **Gateways**: Ingress/egress gateway management is a first-class documentation category, reflecting Istio's gateway model.
- **Installing/Updating/Uninstalling**: Standard lifecycle operations, likely involving operators and `IstioCNI`/`Istio` CRDs in the 3.x model.
- Service Mesh 3.x is built on upstream **Istio** with the **Sail Operator** (replacing the older Maistra-based approach from 2.x).

## Exam-Relevant Points

- Know that OpenShift Service Mesh **3.x** exists and is the current major version line.
- The documentation structure hints at testable areas: **installation**, **gateway configuration**, **observability integration**, and **lifecycle management** (update/uninstall).
- Service Mesh is a separate product/component from the core OpenShift platform, with its own versioning (3.2 vs. OCP 4.x).

