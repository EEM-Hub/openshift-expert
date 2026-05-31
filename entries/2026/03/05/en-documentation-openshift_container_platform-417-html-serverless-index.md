---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/serverless/index
source: sources/en-documentation-openshift_container_platform-417-html-serverless-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:52

## Overview
OpenShift Serverless is a component of OpenShift Container Platform that provides Kubernetes-native building blocks for creating and deploying serverless, event-driven applications. It is based on the Knative project and integrates natively with the OpenShift platform.

## Key Concepts
- **OpenShift Serverless** provides Kubernetes-native primitives for serverless workloads on OpenShift Container Platform
- Applications are **event-driven** — they can scale to zero and scale up in response to demand or events
- Built on **Knative**, the upstream Kubernetes serverless framework
- Two primary subsystems:
  - **Knative Serving** — deploy and auto-scale serverless applications (scale-to-zero)
  - **Knative Eventing** — declarative event source and routing infrastructure
- Serverless is installed and managed via the **OpenShift Serverless Operator**

## Commands and Syntax
This is the top-level landing page; specific commands are covered in sub-pages. Key tooling includes:
- **`kn` CLI** — Knative command-line client for managing serverless resources
- **`oc`** — standard OpenShift CLI also works with Knative CRDs
- Operator installation via **OperatorHub** in the OpenShift web console

## Relationships
- **Operators**: OpenShift Serverless is delivered as an Operator installed from OperatorHub
- **Networking**: Integrates with OpenShift's ingress/routing layer (OpenShift Routes or Kourier/Istio)
- **Eventing**: Connects to sources like Kafka, API servers, and custom event sources
- **Builds**: Can work alongside OpenShift Builds and S2I for building serverless application images
- **Monitoring**: Integrates with OpenShift cluster monitoring stack

## Exam-Relevant Points
- OpenShift Serverless is based on **Knative** and installed via the **OpenShift Serverless Operator**
- It enables **scale-to-zero** behavior — pods are removed when there is no traffic and recreated on demand
- Two core components: **Knative Serving** (request-driven compute) and **Knative Eventing** (event-driven architecture)
- The `kn` CLI is the primary tool for interacting with serverless resources
- Serverless applications are defined using **Knative Service** custom resources (not to be confused with Kubernetes Services)
- Available in OpenShift Container Platform 4.17 (and other supported versions)

