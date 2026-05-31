---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/web_console/capabilities-products-web-console
source: sources/en-documentation-openshift_container_platform-417-html-web_console-capabilities-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:23

## Overview
This page covers optional capabilities and products that can be added to the OpenShift Container Platform 4.17 web console to extend its functionality. These include Operators from OperatorHub, CI/CD pipelines, serverless computing, AI assistance, and a developer hub — all installable through the web console.

## Key Concepts
- **OperatorHub** is the primary mechanism for cluster administrators to install Operators that add capabilities to the web console
- **Web Terminal Operator** provides a browser-based terminal with common CLI tools for cluster interaction
- **Red Hat OpenShift Lightspeed** is a generative AI virtual assistant integrated into the web console using natural language; it was in early access/tech preview as of 4.17
- **Red Hat OpenShift Pipelines** is a cloud-native CI/CD solution based on Kubernetes resources; installed via OperatorHub; adds a **Pipelines** page to the console
- **Red Hat OpenShift Serverless** enables serverless, event-driven application development on OpenShift; installed via OperatorHub
- **Red Hat Developer Hub (RHDH)** provides a centralized software catalog and streamlined development environment; driven by a centralized software catalog for microservices and infrastructure

## Commands and Syntax
- **Installing RHDH via web console:**
  1. Navigate to **Administrator perspective → Overview page**
  2. Click **"Install Red Hat Developer Hub (RHDH) with an Operator"** in the **Getting started resources** tile
  3. Follow the quick start pane instructions to install the Operator, create an instance, and add it to the **OpenShift Console Application** menu
- **Verification:** Check the Application launcher link and verify the Janus IDP instance opens
- **Prerequisite:** Must be logged in with `admin` privileges

## Relationships
- **OperatorHub** → central to installing Pipelines, Serverless, Web Terminal, and other Operators
- **Pipelines** → related to CI/CD workflows, Tekton/Kubernetes-native pipelines
- **Serverless** → related to Knative, event-driven architectures
- **Developer Hub** → related to Backstage/Janus IDP, software catalog concepts
- **Lightspeed** → relates to AI-assisted operations and troubleshooting

## Exam-Relevant Points
- Optional web console capabilities are installed through **OperatorHub** as Operators
- OpenShift Pipelines is based on **Kubernetes resources** (Tekton)
- The Web Terminal Operator provides **browser-based CLI access** to the cluster
- Red Hat Developer Hub installation requires **admin privileges** and is done through a **quick start** on the Administrator perspective Overview page
- RHDH uses the **Janus IDP** platform (upstream Backstage)
- These are all **optional** — not part of the default web console installation

