---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/support/managing-cluster-resources
source: sources/en-documentation-openshift_container_platform-417-html-support-managing-cluster-.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:05

## Overview
This page covers how to manage global cluster resource configurations in OpenShift Container Platform 4.17. Operators apply configuration settings across the cluster, and administrators interact with these resources using the `oc` CLI tool to view, inspect, and edit cluster-wide configuration objects under the `config.openshift.io` API group.

## Key Concepts
- **Global configuration** is applied cluster-wide through Operators that reconcile configuration settings
- Cluster resources visible via `oc api-resources` can be edited directly
- Configuration resources live under the `config.openshift.io` API group
- Custom Resource Definitions (CRDs) define the schema for these configuration objects
- Requires `cluster-admin` role to interact with cluster configuration resources

## Commands and Syntax

```bash
# List all configuration Operators/resources
oc api-resources -o name | grep config.openshift.io

# Explain a specific config resource (view its schema)
oc explain <resource_name>.config.openshift.io

# View current configuration of a resource (YAML output)
oc get <resource_name>.config -o yaml

# Edit a cluster resource configuration interactively
oc edit <resource_name>.config -o yaml
```

## Relationships
- **Operators**: Configuration Operators watch these `config.openshift.io` resources and reconcile desired state across the cluster
- **CRDs**: Each config resource is backed by a CRD that defines its schema
- **oc CLI**: The primary tool for interacting with these resources (also accessible via the web console)
- **Cluster Administration**: This is a foundational admin task — understanding how to discover, inspect, and modify cluster-level configs underpins most other administrative operations

## Exam-Relevant Points
- Know that `oc api-resources -o name | grep config.openshift.io` lists all cluster configuration resources
- Know the difference between `oc explain` (schema/documentation), `oc get` (current state), and `oc edit` (modify)
- The `.config.openshift.io` suffix distinguishes cluster-level config resources from other API resources
- `cluster-admin` role is required to view and edit these configuration resources
- Operators are responsible for applying configuration changes — you edit the resource, the Operator reconciles

