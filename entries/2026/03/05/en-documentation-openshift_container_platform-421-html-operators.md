---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/operators
source: sources/en-documentation-openshift_container_platform-421-html-operators.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:53

## Overview
This is the top-level landing page for the Operators section of OpenShift Container Platform 4.21 documentation. It serves as an index covering three main areas: cluster administrators installing and managing Operators, developers creating applications from installed Operators, and building custom Operators using the Operator SDK.

## Key Concepts
- **Operators** are a central mechanism in OpenShift Container Platform for extending cluster functionality
- Three distinct audiences/workflows are addressed:
  - **Cluster administrators**: install and manage Operators on the cluster
  - **Developers**: consume installed Operators to create applications
  - **Operator authors**: build custom Operators using the Operator SDK
- Operators are important enough to warrant their own top-level documentation section (peer to concepts like networking, storage, security)

## Commands and Syntax
No specific commands on this index page — detailed commands live in sub-pages.

## Relationships
- **Operator SDK** — the tooling for building custom Operators
- **OLM (Operator Lifecycle Manager)** — manages Operator installation and lifecycle (covered in sub-pages)
- **OperatorHub** — catalog for discovering and installing Operators
- **CRDs (Custom Resource Definitions)** — Operators extend the Kubernetes API via CRDs
- **Cluster administration** — Operator management is a core admin responsibility
- **Application development** — developers interact with Operators as service providers

## Exam-Relevant Points
- Operators are a first-class concept in OpenShift 4.x — understand the three roles (admin, developer, author)
- Know that Operator SDK is the official tool for building Operators
- Operators span both cluster administration and application development domains
- This is a foundational topic — expect questions on installing, managing, and consuming Operators

