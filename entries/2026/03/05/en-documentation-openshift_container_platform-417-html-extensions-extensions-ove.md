---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extensions/extensions-overview
source: sources/en-documentation-openshift_container_platform-417-html-extensions-extensions-ove.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:16

## Overview
OpenShift Container Platform 4.17 introduces OLM v1 (Operator Lifecycle Manager v1), a next-generation framework for managing cluster extensions. OLM v1 evolves from the original OLM included since OCP 4.0, adding a fully declarative model, improved update control, flexible packaging, and secure catalog communication. As of 4.17, OLM v1 is a Technology Preview feature and not recommended for production use.

## Key Concepts
- **Extensions** enable cluster administrators to extend capabilities for users on their OpenShift cluster
- **OLM v1** is the next-generation iteration of Operator Lifecycle Manager, available as Technology Preview in OCP 4.17
- **ClusterExtension API** (`clusterextension.olm.operatorframework.io`) — consolidated, single-object API for managing installed extensions; replaces the earlier `Operator` API from prior Tech Preview phases
  - Cluster-scoped (indicated by `Cluster` prefix), unlike original OLM where Operators could be namespace- or cluster-scoped
  - Provided by the **Operator Controller** component
- **Catalog API** — provided by the **catalogd** component; unpacks catalogs on-cluster so users can discover installable content (bundle versions, channels, update edges)
- **File-based catalogs** — used to install and manage extensions, similar to existing OLM experience
- Bundle size is **no longer constrained by the etcd value size limit** in OLM v1
- OLM v1 uses **HTTPS encryption** for catalogd server responses
- **Known issue (OCPBUGS-36364):** OLM v1 cannot authenticate private registries, including Red Hat-provided Operator catalogs

## Commands and Syntax
No specific CLI commands are introduced on this page. The key APIs are:
- `ClusterExtension` objects — declarative resource for managing extensions
- `Catalog` objects — resource for defining available catalogs
- Bundle format: `registry+v1`

## Relationships
- **OLM (original)** → OLM v1 is the evolution; original OLM is still included by default in OCP 4
- **Operator Controller** — component that provides the ClusterExtension API
- **catalogd** — component that provides the Catalog API and unpacks catalog content
- **GitOps** — OLM v1's declarative model is designed to support GitOps workflows
- **CRDs / Operators** — Operators are Kubernetes controllers with CRD-based API extensions; OLM v1 aims to manage extensions beyond just Operators
- **etcd** — original OLM had bundle size limits tied to etcd; OLM v1 removes this constraint

## Exam-Relevant Points
- OLM v1 is **Technology Preview** in OCP 4.17 — not production-supported
- The API was renamed from `Operator` to `ClusterExtension` in OCP 4.16
- `ClusterExtension` objects are **cluster-scoped** (not namespace-scoped)
- Two core components: **Operator Controller** (ClusterExtension API) and **catalogd** (Catalog API)
- OLM v1 supports **GitOps workflows** through its fully declarative model
- OLM v1 removes the **etcd value size limit** constraint on bundle size
- OLM v1 uses **HTTPS** for catalog communication (security improvement)
- Original OLM has been included since **OCP 4.0** initial release

