---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/machine_apis
source: sources/en-documentation-openshift_container_platform-421-html-machine_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:47

## Overview
This is the landing page for the Machine APIs reference guide in OpenShift Container Platform 4.21. It serves as an index to the detailed specifications of machine API objects but contains minimal substantive content itself — the actual API object descriptions are in sub-pages.

## Key Concepts
- **Machine APIs** are the API objects that OpenShift uses to manage machine lifecycle (creation, scaling, deletion of nodes)
- This is a **reference guide**, meaning it documents API object schemas and specifications rather than procedures
- Machine APIs are part of the broader **Machine management** subsystem in OpenShift

## Commands and Syntax
No commands or syntax are present on this index page.

## Relationships
- **Machine management**: Machine APIs underpin the MachineSet, Machine, MachineHealthCheck, and MachineAutoscaler objects
- **Cluster API (CAPI)**: OpenShift is transitioning toward upstream Cluster API; the traditional Machine API may coexist or be replaced
- **Infrastructure providers**: Machine API objects have provider-specific specs (AWS, Azure, GCP, vSphere, bare metal, etc.)
- **Node management**: Machines map to Nodes — the Machine API is the declarative layer that drives node provisioning

## Exam-Relevant Points
- Machine APIs are the **declarative interface** for managing compute nodes in OpenShift
- Key API objects to know: **Machine**, **MachineSet**, **MachineHealthCheck**, **MachineAutoscaler**, **ClusterAutoscaler**
- The Machine API is distinct from the newer **Cluster API (CAPI)** — know which is the traditional OpenShift-native approach
- This content applies to OCP 4.21 (latest version documented)

