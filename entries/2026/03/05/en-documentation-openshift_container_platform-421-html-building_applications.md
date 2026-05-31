---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/building_applications
source: sources/en-documentation-openshift_container_platform-421-html-building_applications.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:36

## Overview
This is the landing page for the "Building applications" section of OpenShift Container Platform 4.21 documentation. It covers creating and managing instances of user-provisioned applications, including working with projects and provisioning applications using the Open Service Broker API.

## Key Concepts
- **Building applications** is a top-level documentation category in OCP, focused on the application developer experience
- Covers **user-provisioned applications** — applications deployed and managed by users (as opposed to platform-managed infrastructure components)
- Involves **projects** as the organizational unit for applications
- References the **Open Service Broker API** for provisioning external services

## Commands and Syntax
No commands provided on this index page.

## Relationships
- **Projects**: The namespace/tenancy boundary within which applications are created and managed
- **Open Service Broker API**: A standard API for provisioning and binding to external managed services (databases, message queues, etc.)
- Related to **Builds and BuildConfigs** (Source-to-Image, Dockerfile, custom builds)
- Related to **Deployments** and **DeploymentConfigs** for managing application lifecycle
- Connected to **Image Streams** for tracking container images
- Connected to **Routes and Services** for exposing applications

## Exam-Relevant Points
- "Building applications" is a distinct domain area in OCP — expect exam objectives around creating, configuring, and managing applications
- Projects are the fundamental organizational unit for applications in OpenShift
- The Open Service Broker API is the mechanism for provisioning managed services within OCP
- User-provisioned applications are distinct from operator-managed or infrastructure components

