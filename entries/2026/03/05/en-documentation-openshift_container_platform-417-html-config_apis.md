---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis
source: sources/en-documentation-openshift_container_platform-417-html-config_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:55

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Config API reference guide. It serves as an index to the detailed specifications of all config API objects available in OCP. The page itself contains minimal content beyond navigation structure.

## Key Concepts
- **Config APIs** are a category of API objects in OpenShift Container Platform that govern cluster and component configuration
- Config APIs are distinct from other API groups (e.g., Operator APIs, Security APIs, Network APIs) — they specifically handle platform configuration resources
- The reference covers OCP 4.17 and is versioned alongside the platform (available from OCP 3.0 through 4.21+)
- Config API objects define how the cluster and its components are configured declaratively via Kubernetes-style custom resources

## Commands and Syntax
No specific commands or syntax are provided on this landing page. Config API objects are typically interacted with via:
```bash
# View config API resources
oc api-resources --api-group=config.openshift.io

# Get a specific config object
oc get <resource> -o yaml

# Edit config objects
oc edit <resource>
```

## Relationships
- **Operator APIs**: Operators often watch Config API objects to reconcile desired state
- **Infrastructure & Installation**: Many Config API objects (e.g., `Infrastructure`, `Network`, `OAuth`, `Proxy`, `Scheduler`, `APIServer`) are set during install and govern cluster-wide behavior
- **`config.openshift.io` API group**: The primary API group under which most config resources live
- Related to cluster administration and day-2 operations topics

## Exam-Relevant Points
- Config APIs are the declarative mechanism for cluster-wide configuration in OpenShift
- Understanding the `config.openshift.io` API group is essential for cluster administration tasks
- Config API objects are cluster-scoped (not namespaced) — they apply platform-wide
- Key config resources include: `APIServer`, `Authentication`, `Build`, `Console`, `DNS`, `FeatureGate`, `Image`, `Infrastructure`, `Ingress`, `Network`, `OAuth`, `OperatorHub`, `Project`, `Proxy`, `Scheduler`

