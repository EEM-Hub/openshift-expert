---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/serverless
source: sources/en-documentation-openshift_container_platform-417-html-serverless.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:52

## Overview
OpenShift Serverless is a component of OpenShift Container Platform that provides Kubernetes-native building blocks for creating and deploying serverless, event-driven applications. This is the top-level landing page for the Serverless documentation in OCP 4.17.

## Key Concepts
- **OpenShift Serverless** provides Kubernetes-native primitives for serverless workloads on OpenShift
- Targets **event-driven applications** — apps that respond to events rather than running continuously
- Built on top of **Knative**, the upstream Kubernetes serverless framework (implied by "Kubernetes native building blocks")
- Available as an optional component installed via an Operator on OpenShift Container Platform

## Commands and Syntax
_(This landing page does not include specific commands or configuration syntax. Subpages cover Knative Serving, Knative Eventing, and installation details.)_

## Relationships
- **OpenShift Container Platform**: Serverless is an optional platform capability within OCP
- **Knative Serving**: Handles request-driven compute — deploying and auto-scaling serverless containers (including scale-to-zero)
- **Knative Eventing**: Handles event-driven architectures — event sources, brokers, triggers, and channels
- **Operators**: OpenShift Serverless is installed and managed via the OpenShift Serverless Operator
- **Routes / Ingress**: Serverless services are exposed via Knative routes, which integrate with OpenShift's networking layer

## Exam-Relevant Points
- OpenShift Serverless enables **serverless, event-driven** application deployment on OCP
- It uses **Kubernetes-native building blocks** (not a proprietary abstraction)
- Serverless is an **optional install** on OpenShift, not enabled by default
- Key sub-components to know: **Knative Serving** (auto-scaling, scale-to-zero) and **Knative Eventing** (event sources, brokers, triggers)

