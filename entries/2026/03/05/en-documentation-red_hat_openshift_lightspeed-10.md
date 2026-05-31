---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_lightspeed/1.0
source: sources/en-documentation-red_hat_openshift_lightspeed-10.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:07

## Overview
Red Hat OpenShift Lightspeed 1.0 is an AI-powered assistant integrated into OpenShift Container Platform. This page serves as the top-level documentation hub for Lightspeed, linking out to sections on installation, configuration, operations, and troubleshooting.

## Key Concepts
- **OpenShift Lightspeed** is a separate product/operator with its own versioning (1.0), distinct from OpenShift Container Platform itself.
- It is delivered as an **OpenShift Operator**, subject to the Red Hat operator lifecycle and version compatibility matrix.
- Version compatibility between Lightspeed and the underlying OpenShift Container Platform must be explicitly verified.
- Documentation is organized into five areas: About, Release Notes, Install, Configure, Operate, and Troubleshoot.

## Commands and Syntax
No commands or configuration syntax are provided on this index page. Specific procedures are located in the linked sub-documents (Install, Configure, Operate, Troubleshoot).

## Relationships
- **OpenShift Container Platform**: Lightspeed runs on top of OCP and has version-specific compatibility requirements checked via the Red Hat operator support policy.
- **Operator Lifecycle Manager (OLM)**: As an operator, Lightspeed is installed and managed through OLM.
- **Red Hat Support Policy for Operators**: Compatibility is governed by the platform-agnostic operator support matrix.

## Exam-Relevant Points
- OpenShift Lightspeed is a **separate, versioned product** (1.0) installed as an operator on OpenShift Container Platform.
- You must verify **version compatibility** between Lightspeed and your OCP version before installation.
- Lightspeed is categorized as a **platform-agnostic operator** in Red Hat's support policy.
- The operational lifecycle follows standard operator patterns: Install → Configure → Operate → Troubleshoot.

