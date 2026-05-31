---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/building-applications-overview
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-bui.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:32

## Overview
This page provides a high-level overview of building applications in OpenShift Container Platform 4.17, covering the lifecycle from project creation through application deployment, including the tools (web console, CLI, Operators) and resources (Deployments, Helm) available for each stage.

## Key Concepts
- **Projects** are the organizational unit for managing applications in isolation; they control access, roles, and resource boundaries.
- Applications can be created from multiple sources: **Git repositories, JAR files, devfiles, developer catalog, Operators, source/binary code, images, and templates**.
- Three primary interfaces for application management: **Developer perspective (web console)**, **OpenShift CLI (`oc`)**, and **installed Operators**.
- **Idling** allows cluster administrators to reduce resource consumption by scaling down unused application resources.
- **Red Hat Marketplace** provides certified container-based software for both public cloud and on-premise environments.

## Commands and Syntax
- No specific commands shown on this overview page; it references deeper docs for:
  - Project creation/management via CLI (including impersonation for creating projects as a different user)
  - Application creation via `oc` CLI
  - Deployment management via `Deployment` and `DeploymentConfig` objects

## Relationships
- **Projects** → prerequisite for application creation; tied to RBAC (roles and permissions)
- **Deployments / DeploymentConfig** → mechanism for running applications; connects to deployment strategies
- **Helm** → alternative deployment method for applications and services
- **Operators** → installed by cluster admins; used to create applications from the web console
- **Monitoring** → post-deployment activity using Developer perspective metrics
- **Self-provisioning** → cluster admin can disable authenticated users from creating their own projects

## Exam-Relevant Points
- You **must have a project** (or access to one with appropriate roles) before creating an application.
- Applications can be created via **three methods**: Developer perspective, CLI (`oc`), or installed Operators.
- Cluster admins can **prevent self-provisioning** of new projects by authenticated user groups.
- Project provisioning uses a **customizable template** via an API endpoint.
- **`Deployment` and `DeploymentConfig`** are the two object types for deploying applications.
- **Idling scalable resources** is an admin function to reduce resource consumption for idle applications.
- Deployment strategies are used to **reduce downtime** during application changes or upgrades.

