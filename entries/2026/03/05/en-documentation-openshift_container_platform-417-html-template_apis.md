---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/template_apis
source: sources/en-documentation-openshift_container_platform-417-html-template_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:09

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Template APIs reference guide. It serves as an index to the detailed specifications of template-related API objects. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- **Template APIs** are a category of API objects in OpenShift Container Platform
- Templates are an OpenShift-specific extension (not present in upstream Kubernetes)
- The Template API group includes objects for defining reusable application blueprints
- Key API objects in this group typically include:
  - **Template** — defines a set of parameterized resources that can be instantiated together
  - **TemplateInstance** — represents an instantiated template (tracks what was created)
  - **BrokerTemplateInstance** — used by the template service broker to track provisioned templates

## Commands and Syntax
No commands or configuration syntax are provided on this landing page. Template-related operations typically use:
```bash
# Process a template
oc process <template-name> -p PARAM=value | oc apply -f -

# List available templates
oc get templates -n openshift

# Describe a template
oc describe template <template-name>

# Create resources from a template
oc new-app --template=<template-name> -p PARAM=value
```

## Relationships
- **Template APIs** are distinct from other OpenShift API groups (Operator, Security, Network, etc.)
- Templates relate to **Projects/Namespaces** — templates can be project-scoped or cluster-scoped (in the `openshift` namespace)
- Templates connect to the **Service Catalog / Template Service Broker** (deprecated in 4.x but API objects remain)
- Overlaps with **Helm Charts** which serve a similar parameterized deployment purpose in newer workflows

## Exam-Relevant Points
- Templates are an **OpenShift-specific** concept not found in vanilla Kubernetes
- Templates allow **parameterized resource definitions** — users supply values at instantiation time
- The `openshift` namespace contains **cluster-level shared templates** available to all projects
- `oc process` is the command to render a template into a resource list
- `oc new-app --template=` can both process and create resources in one step
- Templates are considered a **legacy pattern** in newer OpenShift versions; Helm and Operators are preferred for complex applications

