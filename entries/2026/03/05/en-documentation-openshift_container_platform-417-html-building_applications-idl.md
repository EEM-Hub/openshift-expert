---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/building_applications/idling-applications
source: sources/en-documentation-openshift_container_platform-417-html-building_applications-idl.md
---
# Overview

**Date:** 2026-03-05
**Time:** 13:34

## Overview
Idling applications is an OpenShift Container Platform feature that allows cluster administrators to reduce resource consumption (and cost on public clouds) by scaling down unused scalable resources to zero replicas. When network traffic is directed to idled resources, they are automatically unidled (scaled back up) and normal operation resumes.

## Key Concepts
- **Idling** scales replicas of unused scalable resources to `0` to conserve resources
- **Unidling** restores resources to their previous replica count when network traffic arrives
- Scalable resources include deployment configs, replication controllers, and others
- Idling works at the **service** level — it finds all scalable resources associated with a service and scales them down
- The service is marked as idled when the `oc idle` command is run
- Primarily useful in **public cloud** deployments where cost correlates with resource consumption
- Applications are composed of services and other scalable resources; idling an application means idling all associated resources

## Commands and Syntax

**Idle a single service:**
```bash
oc idle <service>
```

**Idle multiple services (from a file, one service per line):**
```bash
oc idle --resource-names-file <filename>
```

**Manually unidle by scaling up a DeploymentConfig:**
```bash
oc scale --replicas=1 dc <dc_name>
```

## Relationships
- **Services** — idling targets services and their associated scalable resources
- **DeploymentConfigs / ReplicationControllers** — the actual resources that get scaled to zero
- **Routes / HAProxy Router** — automatic unidling via network traffic is only supported by the default HAProxy router
- **Project scope** — the `oc idle` command operates within a single project; must be run per-project for cluster-wide idling

## Exam-Relevant Points
- The `oc idle` command is **limited to a single project** — it cannot idle across multiple projects in one invocation
- Automatic unidling is **only supported by the default HAProxy router**
- Unidling happens automatically on incoming network traffic (to services or through routes)
- Applications can also be **manually unidled** using `oc scale`
- The `--resource-names-file` option accepts a file with one service name per line for bulk idling

