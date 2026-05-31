---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/template_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-template_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:07

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Template APIs reference guide. It serves as an index to the detailed specifications of template API objects available in OpenShift. The actual content is minimal — it introduces the section without providing substantive technical detail on individual API objects.

## Key Concepts
- **Template APIs** are a category of API objects in OpenShift Container Platform
- Templates are an OpenShift-specific extension to Kubernetes (not a core Kubernetes concept)
- Template API objects have detailed specifications documented as part of the OCP API reference
- This section covers OCP 4.17 and is versioned across multiple releases (back to 3.0)

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. Template-related commands typically include:
- `oc process` — process a template into a list of resources
- `oc new-app --template=<name>` — create an application from a template
- `oc get templates` — list available templates

## Relationships
- **Template APIs** relate to the broader OpenShift API object model alongside Workload APIs, Network APIs, Storage APIs, etc.
- Templates connect to **Projects/Namespaces** (templates are scoped to namespaces or available cluster-wide)
- Templates relate to **BuildConfigs, DeploymentConfigs, Services, Routes** — the typical objects a template instantiates
- Templates are part of the OpenShift-specific API group (`template.openshift.io/v1`)

## Exam-Relevant Points
- Templates are an **OpenShift-specific** resource type, not available in vanilla Kubernetes
- Templates allow parameterized resource creation — users can define parameters that get substituted at processing time
- The Template API belongs to the `template.openshift.io` API group
- Templates can be stored in a namespace or in the `openshift` namespace for cluster-wide availability
- Know the difference between Templates (OpenShift-native) and Helm charts (Kubernetes-native alternative)

