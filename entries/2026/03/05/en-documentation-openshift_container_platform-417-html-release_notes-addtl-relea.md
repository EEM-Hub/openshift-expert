---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/release_notes/addtl-release-notes
source: sources/en-documentation-openshift_container_platform-417-html-release_notes-addtl-relea.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:37

## Overview
This page serves as an index of release notes for additional Red Hat products and operators that integrate with OpenShift Container Platform 4.17 but are not part of the core OCP release notes. It lists downstream Red Hat products only (not upstream/community projects).

## Key Concepts
- OCP 4.17 has a **core set of release notes** and a separate set of **additional release notes** for related components
- Only **downstream Red Hat products** are listed; upstream/community release notes are excluded
- These components are delivered as **Operators** or **standalone products** that extend OCP functionality
- Components span multiple domains: networking, security, observability, storage, CI/CD, virtualization, and developer tools

## Commands and Syntax
No commands or configuration syntax on this page — it is purely a directory/index page linking to component-specific release notes.

## Relationships
The listed components map to key OCP functional areas:

| Category | Components |
|----------|-----------|
| **Networking** | AWS Load Balancer Operator, External DNS Operator, Network Observability Operator |
| **Security & Compliance** | cert-manager Operator, Compliance Operator, File Integrity Operator, NBDE Tang Server Operator, Security Profiles Operator |
| **Observability** | Cluster Observability Operator (COO), Logging, Distributed Tracing, OpenTelemetry, Power Monitoring |
| **CI/CD & Developer Tools** | Builds, OpenShift Pipelines, OpenShift GitOps, Dev Spaces, Developer Hub |
| **Workload Management** | Kube Descheduler, Custom Metrics Autoscaler, Run Once Duration Override, Secondary Scheduler |
| **Virtualization & Containers** | OpenShift Virtualization, Sandboxed Containers, Windows Containers |
| **Backup & Migration** | OADP, Migration Toolkit for Containers (MTC) |
| **Serverless & Service Mesh** | OpenShift Serverless, Service Mesh 2.x/3.x |
| **Infrastructure** | Hosted Control Planes, OpenShift Local (CRC) |

## Exam-Relevant Points
- Know that **Operators are the primary extension mechanism** for OCP — most additional components are delivered as Operators
- **Hosted control planes** is a distinct deployment topology with its own release cycle
- **Service Mesh has two active major versions** (2.x and 3.x) — 3.x was in tech preview at time of writing
- **OpenShift Local** (formerly CodeReady Containers/CRC) uses upstream documentation, unlike all other listed components
- **OADP** (OpenShift API for Data Protection) is the backup/restore solution for OCP
- **MTC** (Migration Toolkit for Containers) is the supported migration path between OCP versions/clusters
- Security-related Operators to remember: **cert-manager, Compliance Operator, File Integrity Operator, Security Profiles Operator, NBDE Tang Server Operator**
- **Custom Metrics Autoscaler** is based on KEDA and has its own Operator
- These components have **independent release cycles** from core OCP — their versions do not necessarily match OCP 4.17

