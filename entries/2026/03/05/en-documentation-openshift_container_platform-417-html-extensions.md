---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extensions
source: sources/en-documentation-openshift_container_platform-417-html-extensions.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:16

## Overview
This page introduces the Extensions section of OpenShift Container Platform 4.17 documentation, which covers installing, managing, and configuring extensions and Operators using Operator Lifecycle Manager (OLM) v1. OLM v1 is explicitly marked as a Technology Preview feature.

## Key Concepts
- **Extensions** are the broad category for add-on capabilities in OpenShift, including Operators
- **OLM v1** is the next-generation Operator Lifecycle Manager, replacing the original OLM
- **Technology Preview** status means OLM v1 is not yet supported for production use and may change without notice
- OLM v1 handles installing, managing, and configuring extensions/Operators on the cluster

## Commands and Syntax
No specific commands or syntax are provided on this landing page — it serves as a table of contents linking to sub-pages with detailed procedures.

## Relationships
- **Operator Lifecycle Manager (OLM)**: OLM v1 is the successor to the GA OLM (sometimes called "OLM v0" or "classic OLM") that has been part of OpenShift since 4.x
- **Operators**: Extensions are a superset concept; Operators are one type of extension managed by OLM v1
- **Technology Preview features**: Governed by Red Hat's Technology Preview support policy — not for production workloads
- **OpenShift 4.17**: OLM v1 is available starting in this version as Tech Preview

## Exam-Relevant Points
- OLM v1 is **Technology Preview** in OpenShift 4.17 — know the distinction between GA and Tech Preview features
- The term "extensions" in OLM v1 generalizes beyond just Operators
- OLM v1 coexists with classic OLM; the original OLM remains the supported/GA mechanism for Operator management
- Understanding that OLM v1 represents a significant architectural shift in how OpenShift manages cluster extensions

