---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/config_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-config_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:51

## Overview
This is the landing page for the OpenShift Container Platform 4.17 Config APIs reference guide. It serves as an index to the detailed specifications of config API objects available in OpenShift. The page itself contains minimal content beyond navigation to the full reference documentation.

## Key Concepts
- **Config APIs** are a category of API objects in OpenShift Container Platform that govern cluster and component configuration
- Config APIs are distinct from other API groups (Operator, Console, Security, etc.) and focus on declarative configuration resources
- The reference covers OCP 4.17 specifically, though config APIs exist across all 4.x versions
- Config API objects define how the cluster and its components are configured (e.g., `APIServer`, `Authentication`, `DNS`, `FeatureGate`, `Image`, `Infrastructure`, `Ingress`, `Network`, `Node`, `OAuth`, `Project`, `Scheduler`, `Proxy`)

## Commands and Syntax
No specific commands or configuration syntax are provided on this index page. Config API objects are typically managed via:
```bash
# View config API resources
oc api-resources --api-group=config.openshift.io

# Get a specific config resource
oc get <resource-name>.config.openshift.io cluster -o yaml

# Edit a config resource
oc edit <resource-name>.config.openshift.io cluster
```

## Relationships
- **Cluster Operators**: Config API objects are consumed by cluster operators that reconcile desired configuration state
- **Installation**: Many config API objects are initially set during cluster installation and can be modified post-install
- **Infrastructure & Platform**: Config APIs define infrastructure-level settings (cloud provider, network topology, DNS)
- **Authentication & OAuth**: Config APIs control cluster authentication mechanisms
- **Operator APIs**: Operators watch config API resources and act on changes

## Exam-Relevant Points
- Config APIs live under the `config.openshift.io` API group
- Most config API resources are cluster-scoped singletons named `cluster`
- Config APIs are the declarative way to manage cluster-wide settings (authentication, networking, image policies, scheduling, ingress)
- Understanding which config API object controls which cluster behavior is essential for cluster administration tasks

