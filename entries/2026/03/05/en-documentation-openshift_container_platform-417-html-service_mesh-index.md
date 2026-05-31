---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/service_mesh/index
source: sources/en-documentation-openshift_container_platform-417-html-service_mesh-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:52

## Overview
This is the top-level landing page for the **Service Mesh** section of OpenShift Container Platform 4.17 documentation. It serves as an index page pointing to sub-topics covering Service Mesh installation, usage, and release notes. The page itself contains no substantive technical content beyond identifying the section scope.

## Key Concepts
- **Service Mesh** is a distinct capability area within OpenShift Container Platform, significant enough to have its own top-level documentation section
- Service Mesh in OpenShift covers three main areas: **installation**, **usage**, and **release notes**
- Available across many OCP versions (documented from 3.x through 4.17+), indicating it is a long-standing, mature feature area
- Red Hat packages Service Mesh as an integrated part of the OpenShift platform rather than a standalone product

## Commands and Syntax
_(No commands or configuration syntax on this index page.)_

## Relationships
- **OpenShift Container Platform**: Service Mesh is a top-level documentation section within OCP, on par with other major feature areas (Networking, Security, Storage, etc.)
- **Istio / Envoy**: OpenShift Service Mesh is built on upstream Istio (with Envoy sidecar proxies), though this page doesn't state it explicitly — sub-pages will cover the architecture
- **Operators**: Service Mesh is deployed via Operators (Red Hat OpenShift Service Mesh Operator and dependencies like Kiali, Jaeger/Tempo)
- **Networking**: Service Mesh overlaps with OCP networking concepts (ingress, routes, network policy) but operates at a higher layer (L7 traffic management, mTLS, observability)

## Exam-Relevant Points
- Service Mesh is a **recognized, testable topic area** in OpenShift certification — its presence as a top-level section signals exam relevance
- Know that OpenShift Service Mesh documentation covers **installation, usage, and release notes** as its primary sub-areas
- Service Mesh has been available since OCP 3.x, indicating candidates should understand it as a core platform capability, not an add-on experiment

