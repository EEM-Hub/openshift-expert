---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/operators/operators-overview
source: sources/en-documentation-openshift_container_platform-417-html-operators-operators-overv.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:22

## Overview
Operators are the primary mechanism in OpenShift Container Platform for packaging, deploying, and managing services on both the control plane and for user applications. They integrate with Kubernetes APIs and CLI tools, automate Day 1 (installation/configuration) and Day 2 (scaling, backups) operations, and are managed by two distinct systems depending on their purpose: the Cluster Version Operator (CVO) for cluster Operators, and Operator Lifecycle Manager (OLM) for optional add-on Operators.

## Key Concepts
- **Operators** are the preferred method of packaging, deploying, and managing services in OpenShift
- Operators integrate with Kubernetes APIs and CLI tools (`kubectl`, `oc`)
- Operators handle monitoring, health checks, OTA updates, and desired-state enforcement
- **Day 1 operations**: installation and configuration
- **Day 2 operations**: autoscaling, backups, ongoing maintenance
- Two management systems:
  - **Cluster Operators** — managed by the **Cluster Version Operator (CVO)**, installed by default for cluster functions
  - **OLM-based Operators** (optional add-ons) — managed by **Operator Lifecycle Manager (OLM)**, available for user applications

## Commands and Syntax
No specific commands on this overview page. Developer tasks reference:
- Install **Operator SDK CLI** to author Operators
- Create Operators using Go, Ansible, Java, or Helm
- Build, test, and deploy with Operator SDK

Administrator tasks reference:
- Manage custom catalogs
- Install Operators from **OperatorHub**
- View Operator status, manage Operator conditions
- Upgrade/delete installed Operators
- Configure proxy support
- Use OLM in disconnected environments

## Relationships
- **CVO** → manages Cluster Operators (core platform)
- **OLM** → manages add-on Operators (user-installable)
- **Operator SDK** → tooling for developing OLM-based Operators
- **OperatorHub** → discovery/installation interface for OLM-based Operators
- Connects to: Kubernetes API, `oc` CLI, Machine Management (lifecycle hooks), disconnected environment workflows

## Exam-Relevant Points
- Know the distinction: **CVO manages Cluster Operators** vs **OLM manages add-on Operators**
- Operators automate both **Day 1** (install/config) and **Day 2** (scale/backup) operations
- Four Operator types by SDK: **Go, Ansible, Java, Helm**
- Cluster Operators are **installed by default**; OLM-based Operators are **optional**
- Administrators can allow **non-cluster-admins** to install Operators (policy delegation)
- OLM supports **disconnected/restricted network** environments
- Operators are **Kubernetes-native** — they extend the Kubernetes API with custom resources

