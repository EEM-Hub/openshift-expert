---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/config_apis
source: sources/en-documentation-openshift_container_platform-421-html-config_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:38

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Config APIs reference guide. It serves as an index to the detailed specifications of config API objects but contains no substantive technical content itself — it simply introduces the reference documentation section.

## Key Concepts
- **Config APIs** are a category of API objects in OpenShift Container Platform that govern cluster configuration.
- Config APIs are distinct from other API groups (e.g., Operator APIs, OAuth APIs, Machine APIs) — they specifically handle platform configuration resources.
- The reference is version-specific (4.21 in this case) and available in multi-page, single-page, and PDF formats.

## Commands and Syntax
No commands or configuration syntax are provided on this index page.

## Relationships
- Config APIs sit alongside other OpenShift API groups: **Operator APIs**, **OAuth APIs**, **Machine APIs**, **Console APIs**, **Image APIs**, **Network APIs**, etc.
- Config API objects typically define cluster-wide settings consumed by operators and controllers (e.g., `Infrastructure`, `Ingress`, `DNS`, `Proxy`, `Network`, `OAuth`, `Scheduler`, `APIServer`, `FeatureGate`).
- Changes to Config API resources often trigger reconciliation by **Cluster Operators**.

## Exam-Relevant Points
- Know that OpenShift organizes its APIs into distinct groups, and **Config APIs** is one such group covering cluster configuration resources.
- Config API objects are cluster-scoped resources that define how the platform behaves (networking, authentication, scheduling, etc.).
- This page is an index only — the actual testable content resides in the individual Config API object reference pages.

