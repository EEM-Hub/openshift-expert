---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/getting_started
source: sources/en-documentation-openshift_container_platform-417-html-getting_started.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:18

## Overview
This is the landing page for the OpenShift Container Platform 4.17 "Getting Started" guide. It serves as an entry point covering foundational Kubernetes and OpenShift terminology, a walkthrough of the OCP web console, and introductory application creation using the CLI.

## Key Concepts
- **OpenShift Container Platform (OCP)** is a Red Hat product built on Kubernetes
- The Getting Started guide targets new users and covers three areas:
  - Common Kubernetes and OpenShift terminology/definitions
  - Web console walkthrough
  - Application creation and building via CLI
- OCP 4.17 is the version documented here

## Commands and Syntax
No specific commands are provided on this landing page — they are contained in the sub-pages (CLI application creation walkthrough).

## Relationships
- **Kubernetes**: OCP builds on Kubernetes; understanding Kubernetes terms is a prerequisite
- **Web Console**: OCP provides a GUI layer on top of the Kubernetes API
- **CLI (oc)**: The OpenShift CLI is the primary tool for creating and managing applications from the command line
- This section is foundational — it connects to nearly every other OCP topic (builds, deployments, routes, projects)

## Exam-Relevant Points
- OCP has both a **web console** and a **CLI** for cluster interaction — exam tasks may use either
- Understanding the relationship between Kubernetes primitives and OpenShift abstractions is fundamental
- The distinction between Kubernetes-native concepts and OpenShift-specific concepts (e.g., Routes, BuildConfigs, DeploymentConfigs) is frequently tested
- OCP version 4.x uses a fundamentally different architecture than 3.x (operator-based, immutable infrastructure)

