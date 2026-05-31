---
source_url: https://docs.redhat.com/en/documentation/red_hat_openshift_api_management/1
source: sources/en-documentation-red_hat_openshift_api_management-1.md
---
# Overview

**Date:** 2026-03-05
**Time:** 18:06



## Overview

Red Hat OpenShift API Management (version 1) is a managed service that provides API management capabilities on top of OpenShift. This page serves as the top-level documentation index, organizing guides into Plan, Get Started, and Manage categories.

## Key Concepts

- **Managed service**: OpenShift API Management is delivered as a managed service (not self-hosted), with a defined service definition covering benefits and options
- **Based on 3scale**: OpenShift API Management is built on Red Hat 3scale API Management, adapted for the managed OpenShift (ROSA/OSD) environment
- **Documentation categories**: Plan → Get Started → Manage lifecycle
- **User management**: Dedicated process for adding users to the API management platform
- **API configuration**: Supports adding and configuring APIs through the managed platform

## Commands and Syntax

No CLI commands are present on this index page — it is a navigation/landing page pointing to sub-guides.

## Relationships

- **OpenShift Dedicated / ROSA**: OpenShift API Management runs as an add-on to managed OpenShift offerings
- **3scale API Management**: The underlying technology; OpenShift API Management is essentially a managed/hosted version of 3scale
- **Developer Portal**: API management typically includes developer portal capabilities for API consumers
- **SSO / User Management**: Integrates with Red Hat SSO for user authentication and access control

## Exam-Relevant Points

- OpenShift API Management is a **managed service** add-on, not a self-installed operator — understand the distinction from self-managed 3scale
- The lifecycle flow is **Plan → Get Started → Manage**
- Know that this is version 1 of the product and has its own release notes separate from OpenShift Container Platform
- User provisioning for API Management is a distinct step from OpenShift cluster user management
- This product has a formal **Service Definition** document defining SLAs and scope of the managed service

