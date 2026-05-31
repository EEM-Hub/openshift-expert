---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/red-hat-marketplace
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-red.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:36

## Overview
The Red Hat Marketplace is an open cloud marketplace for discovering and accessing certified software for container-based environments running on public clouds and on-premises. It integrates with OpenShift Container Platform to allow cluster administrators to manage software, provide developer self-service access, and track application usage against subscriptions or quotas.

## Key Concepts
- **Red Hat Marketplace** — open cloud marketplace at marketplace.redhat.com for certified containerized software
- **Marketplace Operator** — installed during cluster connection; updates image registry secrets, manages the catalog, and reports application usage
- **Cluster connection** — process of linking an OCP cluster to the Marketplace, enabling software management and usage tracking
- **Usage tracking** — application usage is correlated against subscriptions/quotas and billed to the user's organization
- **Self-service access** — developers can deploy application instances without cluster admin involvement once operators are installed

## Commands and Syntax
- No CLI commands described; all interactions are via web console or Marketplace web app
- **Install apps**: OperatorHub in OCP web console → search Marketplace operators, or use marketplace.redhat.com directly
- **View installed apps**: Web console → **Operators → Installed Operators**
- **Deploy instances (Admin)**: Browse CRDs in the Installed Operators list
- **Deploy instances (Dev)**: Use Developer perspective catalog within a project

## Relationships
- **OperatorHub / OLM**: Marketplace apps are installed through OperatorHub, leveraging the Operator Lifecycle Manager
- **Image registry secrets**: The Marketplace Operator updates pull secrets to enable access to certified container images
- **Developer vs Administrator perspectives**: Developers consume installed operators to create instances; administrators handle installation, CRD management, and usage tracking
- **Subscriptions/Quotas**: Usage data feeds into Red Hat subscription and billing management

## Exam-Relevant Points
- The Marketplace Operator performs three functions: updates image registry secrets, manages the catalog, and reports usage
- Marketplace apps can be installed from **either** OperatorHub in OCP **or** the Marketplace web app
- The **Developer perspective** does NOT include Operator installation or usage tracking — those are Administrator-only
- Administrators can launch application instances by browsing **CRDs** in the Installed Operators list
- Users added via Marketplace have usage tracked and billed to their organization

