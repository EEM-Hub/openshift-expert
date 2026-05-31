---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extensions/architecture
source: sources/en-documentation-openshift_container_platform-417-html-extensions-architecture.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:14

## Overview
This page describes the architecture of Operator Lifecycle Manager (OLM) v1 in OpenShift Container Platform 4.17. OLM v1 is a Technology Preview feature composed of two main components—Operator Controller and Catalogd—that together provide a microservices-based approach to installing and managing Operators and extensions on Kubernetes clusters.

## Key Concepts
- **OLM v1** is a Technology Preview feature (not production-supported) that replaces/evolves the original OLM architecture
- **Operator Controller** is the central component; it extends Kubernetes with an API for installing and managing Operators, and consumes information from catalogd
- **Catalogd** unpacks file-based catalog (FBC) content from container images, making metadata about installable extensions available to on-cluster clients
- **ClusterExtension** is the new single API object representing an installed extension — it replaces the previous multi-object approach (Subscription + OperatorGroup)
- **ClusterExtension objects are cluster-scoped** — unlike classic OLM where Operators could be namespace-scoped or cluster-scoped
- **Single ownership principle**: each Kubernetes object can only be owned by one ClusterExtension at a time; bundles providing the same CRD can only be installed once
- **Cluster extensions cannot share objects** — no joint management of Deployments, CRDs, Services, etc.
- **Known limitation**: OLM v1 cannot authenticate to private registries (e.g., Red Hat-provided catalogs) — OCPBUGS-36364
- **Unique naming required**: all Operators/extensions available on a cluster must have unique bundle and package names; no mechanism to specify a catalog during install if multiple catalogs exist

## Commands and Syntax

**ClusterExtension CR (basic)**
```yaml
apiVersion: olm.operatorframework.io/v1alpha1
kind: ClusterExtension
metadata:
  name: <operator_name>
spec:
  packageName: <package_name>
  installNamespace: <namespace_name>
  channel: <channel_name>
  version: <version_number>
```

**Target version strategies:**
- **Channel**: `channel: latest` — auto-updates when new releases are published to the channel
- **Pinned version**: `version: "1.11.1"` — no auto-update; must manually edit CR to change version
- **Version range**: `version: ">1.11.1"` — installs latest version matching the range

**Apply a ClusterExtension CR:**
```shell
oc apply -f <extension_name>.yaml
```

**Key spec fields:** `packageName`, `installNamespace`, `serviceAccount.name`, `channel`, `version`

## Relationships
- **OLM v1 vs OLM (classic)**: OLM v1 consolidates Subscription + OperatorGroup into a single ClusterExtension object; changes scoping model from namespace/cluster to cluster-only
- **Catalogd → Operator Controller**: Catalogd provides catalog metadata that Operator Controller consumes to resolve and install extensions
- **File-based catalogs (FBC)**: Catalogd unpacks FBC content from container images — connects to catalog management topics
- **Multitenancy and Operator colocation**: OLM v1's cluster-scoped ClusterExtension changes the multitenancy model from classic OLM
- **registry+v1 bundle format**: ClusterExtension supports Operators packaged in this format

## Exam-Relevant Points
- OLM v1 is **Technology Preview** in OCP 4.17 — not supported under production SLAs
- The API group is `olm.operatorframework.io/v1alpha1` and the resource is `ClusterExtension`
- ClusterExtension is **cluster-scoped only** (key difference from classic OLM)
- Three ways to specify version: **channel** (auto-update), **exact version** (pinned), **version range** (comparison string)
- Specifying an exact version **pins** the Operator — manual CR edit required to update
- Specifying a channel enables **automatic updates** to the latest resolvable version in that channel
- Single ownership: a CRD-providing bundle can only be installed **once** per cluster
- OLM v1 has **two components**: Operator Controller and Catalogd
- OLM v1 currently **cannot authenticate private registries** (known issue)
- If multiple catalogs exist, there is **no mechanism to specify which catalog** to install from — unique names are required

