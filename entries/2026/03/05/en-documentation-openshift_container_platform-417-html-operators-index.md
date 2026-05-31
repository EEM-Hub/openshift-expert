---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operators/index
source: sources/en-documentation-openshift_container_platform-417-html-operators-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:21

## Overview
This is the top-level landing page for the Operators section of OpenShift Container Platform 4.17 documentation. It serves as an index for all Operator-related content, covering installation and management of Operators by cluster administrators, using Operators as a developer, and building custom Operators with the Operator SDK.

## Key Concepts
- **Operators** are a method of packaging, deploying, and managing Kubernetes-native applications in OpenShift
- The Operators documentation is organized into three audience tracks:
  - **Cluster administrators**: installing and managing Operators
  - **Developers**: creating applications from installed Operators
  - **Operator authors**: building custom Operators using the Operator SDK
- Operators are a central architectural component of OpenShift Container Platform 4.x — the platform itself is composed of Operators

## Commands and Syntax
No specific commands on this index page. Subtopics cover:
- OLM (Operator Lifecycle Manager) operations
- `oc` CLI commands for Operator management
- Operator SDK commands for building Operators

## Relationships
- **Cluster Administration**: Operators are managed by cluster admins and interact with RBAC, namespaces, and cluster resources
- **OLM (Operator Lifecycle Manager)**: The subsystem that handles Operator installation, updates, and lifecycle
- **OperatorHub**: The catalog interface for discovering and installing Operators
- **CRDs (Custom Resource Definitions)**: Operators extend the Kubernetes API via CRDs
- **Operator SDK**: The toolchain for building custom Operators (Go, Ansible, Helm-based)
- **Subscriptions and CatalogSources**: Resources that define how Operators are installed and updated

## Exam-Relevant Points
- OpenShift 4.x is fundamentally built on Operators — cluster Operators manage core platform components
- Three distinct roles interact with Operators: cluster admin (install/manage), developer (consume), Operator author (build)
- Understanding the distinction between **cluster Operators** (ship with the platform) and **optional Operators** (installed via OLM/OperatorHub) is critical
- The Operator SDK supports three project types: Go, Ansible, and Helm
- OLM manages the full lifecycle: installation, upgrades, and RBAC for Operators

