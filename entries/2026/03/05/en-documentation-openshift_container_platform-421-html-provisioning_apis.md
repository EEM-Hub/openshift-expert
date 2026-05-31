---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/provisioning_apis
source: sources/en-documentation-openshift_container_platform-421-html-provisioning_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:54

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Provisioning APIs reference guide. It serves as an index to the API objects used for provisioning infrastructure and bare-metal hosts in OpenShift. The page itself contains minimal content beyond navigation — the substance lives in its sub-pages covering individual API resources.

## Key Concepts
- **Provisioning APIs** are a distinct category of OpenShift API objects focused on infrastructure provisioning (separate from security, config, operator, etc. API groups)
- These APIs define the objects and specifications used to provision and manage the underlying infrastructure that OpenShift runs on
- Available across OCP versions from 3.x through 4.21, indicating long-lived API surface area

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. The detailed API object specifications (fields, types, example manifests) are contained in the sub-pages.

## Relationships
- **Bare Metal Provisioning**: Provisioning APIs underpin the Bare Metal IPI (Installer-Provisioned Infrastructure) workflow, managing `BareMetalHost`, `Provisioning`, and related custom resources
- **Machine API**: Closely related to the Machine API group — provisioning APIs handle lower-level infrastructure while Machine APIs manage the OpenShift-level machine lifecycle
- **Installer**: The provisioning APIs are used by the OpenShift installer when deploying on bare-metal or other infrastructure that requires explicit host management
- **Metal³ / Ironic**: The provisioning stack typically integrates with Metal³ and Ironic for bare-metal host discovery and provisioning

## Exam-Relevant Points
- Provisioning APIs are a recognized, distinct API category in OpenShift (separate from operator, security, config APIs)
- Understanding which API group handles provisioning vs. machine management vs. cluster configuration is important for exam questions about OpenShift architecture
- The API reference applies to OCP 4.21 — version awareness matters for certification exams

