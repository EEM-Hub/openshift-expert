---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operator_apis
source: sources/en-documentation-openshift_container_platform-417-html-operator_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:16

## Overview
This is the landing page for the Operator APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to detailed specifications for all Operator API objects. The page itself contains no substantive technical content beyond identifying the scope of the reference documentation.

## Key Concepts
- **Operator APIs** are the API objects that back OpenShift Operators — the custom resources (CRDs) and their specifications that Operators watch and reconcile.
- This reference covers **OCP 4.17** specifically, with documentation available across versions from 3.0 through 4.21.
- Operator API objects have detailed specifications (fields, types, defaults, validation) documented in this reference.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The actual API object specs (Group, Version, Kind, spec/status fields) are in the linked sub-pages.

## Relationships
- **Operators**: Operator APIs are the CRDs that Operators manage; understanding the API objects is necessary to configure Operator-managed components.
- **Cluster API / Config APIs**: Operator APIs are distinct from the core Kubernetes APIs and the OpenShift config APIs, though Operators often reconcile config objects into lower-level resources.
- **OLM (Operator Lifecycle Manager)**: Manages the lifecycle of Operators, which in turn define these API objects.
- **oc explain**: Can be used to inspect Operator API object schemas from the CLI (`oc explain <resource>`).

## Exam-Relevant Points
- Know that OpenShift extends Kubernetes with its own set of Operator-managed API objects (CRDs) beyond upstream Kubernetes resources.
- Operator APIs are versioned alongside the OCP release (e.g., 4.17) — API fields and behaviors can change between versions.
- Understanding the distinction between **Operator APIs**, **Config APIs**, and **core Kubernetes APIs** is important for navigating OpenShift documentation and troubleshooting.

