---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/template_apis/template-apis
source: sources/en-documentation-openshift_container_platform-417-html-template_apis-template-ap.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:08

## Overview
This page covers the Template APIs available in OpenShift Container Platform 4.17, which define the API resources used for templating workloads. It lists four API objects under the `template.openshift.io/v1` API group (and core `v1`), describing their purpose and stability level.

## Key Concepts
- **BrokerTemplateInstance** (`template.openshift.io/v1`): Holds service broker-related state associated with a TemplateInstance. Part of an experimental API. Compatibility level 1 (stable within a major release for 12 months or 3 minor releases).
- **PodTemplate** (`v1`): A core Kubernetes API object that describes a template for creating copies of a predefined pod. Not OpenShift-specific.
- **Template** (`template.openshift.io/v1`): Contains the inputs needed to produce a Config — the primary object for OpenShift templating. Compatibility level 1.
- **TemplateInstance** (`template.openshift.io/v1`): Requests and records the instantiation of a Template. Part of an experimental API. Compatibility level 1.
- **Compatibility level 1** means the API is stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).
- All four resources are of type `object`.

## Commands and Syntax
No specific commands or configuration syntax are provided on this index page. Template operations are typically performed via:
- `oc process` — process a Template into a list of resources
- `oc new-app --template=<name>` — instantiate a template
- `oc get templates`, `oc get templateinstances`, `oc get brokertemplateinstances` — list template-related resources

## Relationships
- **Templates** are an OpenShift-specific extension to Kubernetes, providing parameterized resource creation.
- **TemplateInstance** tracks the lifecycle of a processed Template, linking the template definition to the actual instantiated resources.
- **BrokerTemplateInstance** connects to the **Service Catalog / Open Service Broker API**, tracking broker-managed provisioning state. (Service Catalog is deprecated in later OCP versions.)
- **PodTemplate** is a lower-level Kubernetes primitive; OpenShift Templates build on top of this concept but are far more general (can template any resource type, not just pods).

## Exam-Relevant Points
- Know the distinction between a **Template** (the definition with parameters) and a **TemplateInstance** (the record of an instantiation).
- The Template API group is `template.openshift.io/v1` — an OpenShift-specific API, not upstream Kubernetes.
- **PodTemplate** is the only core `v1` resource listed here; the others are OpenShift extensions.
- BrokerTemplateInstance is tied to the service broker pattern, which is largely deprecated in favor of Operators.
- Compatibility level 1 guarantees are important for understanding API stability promises in OpenShift.

