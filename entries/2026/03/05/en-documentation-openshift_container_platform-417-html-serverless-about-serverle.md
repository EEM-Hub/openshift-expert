---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/serverless/about-serverless
source: sources/en-documentation-openshift_container_platform-417-html-serverless-about-serverle.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:51

## Overview
OpenShift Serverless is a component of OpenShift Container Platform that enables developers to build and deploy serverless, event-driven applications. It is based on the open source Knative project and provides an enterprise-grade serverless platform with portability across hybrid and multi-cloud environments.

## Key Concepts
- **OpenShift Serverless** provides Kubernetes-native building blocks for serverless and event-driven applications on OpenShift Container Platform
- Based on the **open source Knative project** (https://knative.dev)
- Designed for **hybrid and multi-cloud** portability and consistency
- Described as an **enterprise-grade serverless platform**
- OpenShift Serverless releases on a **different cadence** from OpenShift Container Platform — it has its own separate documentation set

## Commands and Syntax
No commands or configuration syntax are described on this introductory page.

## Relationships
- **Knative**: OpenShift Serverless is the Red Hat enterprise distribution of Knative
- **OpenShift Container Platform**: Serverless is an optional capability installed on top of OCP
- **Kubernetes**: Serverless building blocks are Kubernetes-native (CRDs, operators, etc.)
- **Event-driven architecture**: Serverless ties into eventing patterns (Knative Eventing)
- **Separate documentation**: Full docs live at Red Hat OpenShift Serverless docs site, not inline with OCP docs

## Exam-Relevant Points
- OpenShift Serverless is based on **Knative** (know the upstream project name)
- It provides **Kubernetes-native** building blocks — not a separate runtime
- Key use case: **serverless, event-driven applications**
- It is a **separately released** component from OCP (independent release cadence)
- Supports **hybrid and multi-cloud** environments (portability is a design goal)

