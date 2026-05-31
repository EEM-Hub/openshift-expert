---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/serverless
source: sources/en-documentation-openshift_container_platform-421-html-serverless.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:57

## Overview
This is the top-level landing page for OpenShift Serverless documentation in OpenShift Container Platform 4.21. It serves as an index to the Serverless subsystem covering installation, usage, and release notes. The page itself contains no substantive technical content — it is a navigation entry point.

## Key Concepts
- **OpenShift Serverless** is a supported component of OpenShift Container Platform that enables serverless workloads.
- OpenShift Serverless is based on **Knative**, the Kubernetes-native serverless framework.
- The documentation scope includes **installation**, **usage**, and **release notes**.
- Serverless is available as a distinct documentation section starting from OCP 4.x, indicating it is an optional/add-on capability rather than a core platform component.

## Commands and Syntax
No commands or configuration syntax are provided on this landing page.

## Relationships
- **OpenShift Serverless** is an add-on to **OpenShift Container Platform**, installed via an **Operator** (the OpenShift Serverless Operator).
- Connects to **Knative Serving** (request-driven compute that scales to zero) and **Knative Eventing** (event-driven architectures).
- Related to **Operators/OLM** — Serverless is installed and managed as an Operator.
- Related to **Networking/Routes** — Serverless services expose routes for ingress.
- Related to **Autoscaling** — a core serverless feature is scale-to-zero and autoscaling based on demand.

## Exam-Relevant Points
- OpenShift Serverless is the Red Hat-supported distribution of **Knative** on OpenShift.
- It is installed via the **OpenShift Serverless Operator** from OperatorHub.
- Key capabilities: **Knative Serving** (scale-to-zero HTTP workloads) and **Knative Eventing** (event sources, brokers, triggers).
- Serverless is an **optional component** — it is not part of the default OCP installation.
- This is a landing page only; detailed content resides in sub-pages covering installation, Serving, Eventing, and functions.

