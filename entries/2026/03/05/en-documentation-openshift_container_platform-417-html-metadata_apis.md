---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/metadata_apis
source: sources/en-documentation-openshift_container_platform-417-html-metadata_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:15

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Metadata APIs reference guide. It serves as an index to the API objects classified under the "Metadata" category. The page itself contains minimal content beyond identifying the section scope: API objects and their detailed specifications related to metadata.

## Key Concepts
- **Metadata APIs** are a category of OpenShift Container Platform API objects that deal with metadata — data about other resources and their configuration.
- Common metadata API objects in OpenShift include resources like `ClusterVersion`, `Event`, `Namespace`, `ConfigMap`, `Secret`, and similar objects that describe, label, annotate, or provide information about other cluster resources.
- This is a **reference guide**, meaning it provides spec-level detail on fields, types, and structure rather than conceptual explanations.

## Commands and Syntax
No commands or configuration syntax are provided on this index page.

## Relationships
- **API categories**: OpenShift groups its APIs into categories (Metadata, Workloads, Networking, Storage, Security, Config, Operator, etc.). Metadata APIs are one such grouping.
- **Versioning**: Available across OCP versions from 3.x through 4.17, indicating these are long-standing core API objects.
- **Kubernetes foundation**: Most metadata API objects originate from upstream Kubernetes (e.g., `ConfigMap`, `Secret`, `Namespace`, `Event`) with OpenShift-specific additions.

## Exam-Relevant Points
- Know that OpenShift organizes its API reference documentation by functional category, with **Metadata** being one of the primary categories.
- Understand which API objects fall under the metadata classification versus other categories (e.g., workloads, networking).
- The metadata API group includes foundational objects that are prerequisites for understanding higher-level platform features.

