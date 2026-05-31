---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/template_apis
source: sources/en-documentation-openshift_container_platform-421-html-template_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:58

## Overview
This is the reference landing page for Template API objects in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of template-related API resources. The actual content is spread across sub-pages covering individual template API objects.

## Key Concepts
- **Template APIs** are a category of API objects in OpenShift Container Platform that deal with templating functionality
- Templates allow users to define parameterized sets of Kubernetes/OpenShift resources that can be instantiated repeatedly
- Template APIs are part of the broader OpenShift API surface (alongside Workload APIs, Network APIs, etc.)
- This is a **reference guide**, meaning it documents the API object schemas and fields rather than workflows

## Commands and Syntax
No specific commands or configuration syntax are included on this index page. The detailed API object specs (fields, types, required values) are on sub-pages.

## Relationships
- **Templates** relate to the core concept of deploying applications from predefined blueprints in OpenShift
- Templates connect to **DeploymentConfig**, **Service**, **Route**, **BuildConfig** and other API objects that can be included inside a template
- The Template API category typically covers:
  - `Template` — the parameterized resource definition
  - `TemplateInstance` — a record of a processed/instantiated template
  - `BrokerTemplateInstance` — used by the template service broker
- Related to the **Service Catalog** and **Template Service Broker** (deprecated in later versions)
- Templates are an OpenShift-specific extension not present in upstream Kubernetes

## Exam-Relevant Points
- Templates are an **OpenShift-specific API** (not vanilla Kubernetes)
- Templates allow **parameterization** of resource sets — users can pass parameter values at instantiation time
- `oc process` is the CLI command used to process a template and render its resources
- `oc new-app --template=<name>` can instantiate applications from templates
- Templates are being increasingly supplemented by **Helm charts** and **Operators** as the preferred deployment mechanisms in modern OpenShift versions
- Template APIs fall under the broader OpenShift API reference documentation structure

