---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/migration_toolkit_for_containers
source: sources/en-documentation-openshift_container_platform-421-html-migration_toolkit_for_con.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:49

## Overview
The Migration Toolkit for Containers (MTC) is a Red Hat tool for migrating stateful application workloads between OpenShift Container Platform 4 clusters. This landing page introduces the MTC documentation set for OCP 4.21.

## Key Concepts
- **MTC** migrates **stateful application workloads** — workloads that have persistent data (PVs, databases, etc.), not just stateless deployments.
- MTC supports **cluster-to-cluster migration** between OCP 4.x clusters (e.g., 4.14 → 4.21).
- MTC historically also supported OCP 3.x → 4.x migrations, but the current documentation scope is OCP 4 to OCP 4.
- MTC is a separate toolkit/operator, not a built-in platform feature — it must be installed.

## Commands and Syntax
No commands or configuration syntax are present on this index page. MTC operations typically involve:
- Installing the MTC Operator via OperatorHub
- Creating `MigCluster`, `MigStorage`, `MigPlan`, and `MigMigration` custom resources
- Using the MTC web console (hosted on the target cluster)

## Relationships
- **Persistent Storage**: MTC migrates PersistentVolumes, so understanding StorageClasses and PV provisioning is essential.
- **Cluster Infrastructure**: Source and target clusters must have network connectivity for migration.
- **Operators/OLM**: MTC is installed as an Operator via the Operator Lifecycle Manager.
- **OADP (OpenShift API for Data Protection)**: MTC leverages Velero (via OADP) under the hood for backup/restore operations.
- **Registries**: Container image migration may involve internal registry or image stream considerations.

## Exam-Relevant Points
- MTC is the supported tool for migrating **stateful workloads** between OCP 4 clusters.
- MTC handles migration of namespaces, workloads, persistent volumes, and associated resources.
- Know that MTC is an **Operator** installed from OperatorHub — not a CLI-only tool.
- MTC provides both a **web console** and CR-based (custom resource) workflow for managing migrations.
- Two PV migration strategies exist: **move** (direct transfer) and **copy** (snapshot or filesystem copy).
- MTC is distinct from simple redeployment — it preserves state and data during migration.

