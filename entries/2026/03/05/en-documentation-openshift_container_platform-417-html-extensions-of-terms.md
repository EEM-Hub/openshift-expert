---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/extensions/of-terms
source: sources/en-documentation-openshift_container_platform-417-html-extensions-of-terms.md
---
# Overview

**Date:** 2026-03-05
**Time:** 14:16

## Overview
This page defines the core terminology used in the OpenShift Operator Framework, particularly around Operator Lifecycle Manager (OLM). It covers the key abstractions—bundles, catalogs, channels, subscriptions, and more—that govern how Operators are packaged, distributed, discovered, installed, and updated on an OpenShift cluster.

## Key Concepts

- **Bundle**: A collection of an Operator CSV, manifests, and metadata representing a unique installable version of an Operator.
- **Bundle image**: A container image built from Operator manifests containing one bundle; stored in OCI-compliant registries (e.g., Quay.io, DockerHub).
- **Catalog source**: A store of metadata that OLM queries to discover and install Operators and their dependencies.
- **Channel**: A stream of updates for an Operator (e.g., `stable`); the head points to the latest version. An Operator can have multiple channels.
- **Channel head**: The latest known update in a particular channel.
- **Cluster Service Version (CSV)**: A YAML manifest containing Operator metadata (logo, description, version) and technical info (RBAC rules, managed/dependent CRs). Required by OLM to run an Operator.
- **Dependency**: An Operator may depend on another Operator (e.g., Vault depends on etcd). OLM resolves dependencies by finding Operators in a catalog that satisfy required CRD APIs.
- **Index image**: A database snapshot image containing information about Operator bundles (CSVs, CRDs, all versions). Managed with the `opm` CLI tool.
- **Install plan**: A calculated list of resources to be created for automatic CSV installation or upgrade.
- **Multitenancy**: Sharing a cluster among multiple users/groups (tenants), each with common access and privileges, typically scoped by namespace/project.
- **Operator group**: Configures Operators in a namespace to watch for CRs in a list of namespaces or cluster-wide.
- **Package**: A directory enclosing the full release history of an Operator, with each version described by a CSV and CRDs.
- **Registry**: A database storing bundle images with all historical and latest versions across all channels.
- **Subscription**: Keeps CSVs up to date by tracking a channel in a package.
- **Update graph**: Links CSV versions together; Operators can be installed sequentially or skip versions. The graph grows at the head.

## Commands and Syntax

- **`opm`** CLI tool: Used to add or remove Operators from an index image.
- No other specific commands on this page; it is a glossary reference.

## Relationships

- **Bundle → Bundle image → Index image → Registry**: The packaging and distribution chain for Operators.
- **Catalog source → OLM → Install plan → CSV**: The discovery-to-installation pipeline.
- **Subscription → Channel → Package**: The update tracking mechanism.
- **Operator group → Namespace scoping**: Controls which namespaces an Operator watches.
- **CSV → RBAC, CRDs, CRs**: CSV is the central manifest tying Operator identity to its runtime requirements.
- **Dependency resolution** happens at install time via catalog lookups for required CRD APIs.
- **OLM v1** is referenced as Technology Preview — not production-supported.

## Exam-Relevant Points

- A **CSV** is both user-facing metadata (logo, description) and technical specification (RBAC, CRDs) — know both roles.
- **Channels** control update streams; a subscription binds to one channel. An Operator can have multiple channels.
- **Dependency resolution** works through CRD API matching in catalogs, not through package or bundle references directly.
- **Operator groups** define the watch scope (namespace list or cluster-wide) for all Operators in that namespace.
- **Install plans** are the mechanism for automatic install/upgrade — they are a calculated resource list.
- **Index images** are managed with `opm` and contain the full catalog database.
- **Bundle format** is the standard packaging format: bundle → bundle image → index image → registry.
- **Update graph** grows only at the head; versions can be skipped.
- **OLM v1 is Technology Preview** — not supported under production SLAs.

