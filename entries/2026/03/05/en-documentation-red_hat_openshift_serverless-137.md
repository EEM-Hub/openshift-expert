---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_serverless/1.37
source: sources/en-documentation-red_hat_openshift_serverless-137.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:43

## Overview
This is the top-level documentation landing page for Red Hat OpenShift Serverless version 1.37. It serves as a table of contents organizing all major documentation categories for the Serverless platform, which provides Knative-based serverless capabilities (Serving, Eventing, and Functions) on OpenShift Container Platform.

## Key Concepts
- **OpenShift Serverless** is Red Hat's distribution of Knative, providing serverless workload capabilities on OpenShift
- The platform has three core pillars: **Knative Serving** (request-driven compute), **Knative Eventing** (event-driven architectures), and **Functions** (serverless function development)
- Installation is done via the **Serverless Operator**, which manages Knative Serving and Knative Eventing components
- **Knative CLI (`kn`)** is the dedicated CLI for interacting with Knative resources (Functions, Serving, Eventing)
- **Serverless Logic** is an additional capability for workflow/logic orchestration
- Version 1.37 is the current documented version (with versions back to 1.28 available)

## Commands and Syntax
No specific commands on this landing page. The Knative CLI reference and individual sections contain the actual commands.

## Relationships
- **Serverless Operator** → installs and manages Knative Serving and Knative Eventing
- **Integrations** → connects with **OpenShift Service Mesh** and **cost management service**
- **Observability** → ties into **cluster logging**, **metrics** (admin and developer), and **tracing**
- Depends on **OpenShift Container Platform** as the underlying infrastructure
- **Knative CLI** is the primary interface for managing all serverless resources

## Exam-Relevant Points
- OpenShift Serverless is installed via the **Serverless Operator** (not manually)
- There are three distinct Knative components: **Serving**, **Eventing**, and **Functions** — know what each does
- Removal of Serverless is a documented procedure (dedicated section), suggesting it's not just "uninstall the operator"
- The **Knative CLI (`kn`)** is separate from `oc` and covers Functions, Serving, and Eventing
- Serverless integrates with **Service Mesh** — expect questions about this integration
- Observability has both **administrator** and **developer** metrics, indicating role-based monitoring

