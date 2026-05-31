---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/updating_clusters/index
source: sources/en-documentation-openshift_container_platform-417-html-updating_clusters-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:10

## Overview
This is the landing page for the OpenShift Container Platform 4.17 cluster updating (upgrading) documentation. It introduces the concept that OCP clusters can be updated in-place without taking the cluster offline.

## Key Concepts
- **Updating vs. Upgrading**: OpenShift uses "updating" and "upgrading" interchangeably to describe moving a cluster to a newer version.
- **Non-disruptive updates**: Cluster updates do not require taking the cluster offline — this is a core design principle of OCP's update mechanism.
- **Version scope**: This documentation covers OCP 4.17; the update process applies across the 4.x minor version range.

## Commands and Syntax
No specific commands are provided on this landing page; they reside in sub-pages covering the actual update procedures.

## Relationships
- **Cluster lifecycle management**: Updating is a key phase in the ongoing operation of an OCP cluster, alongside installation, configuration, and decommissioning.
- **Release channels and update graphs**: Cluster updates rely on the Cincinnati update service and release channels (stable, fast, candidate, eus) to determine valid upgrade paths.
- **Operator Lifecycle Manager (OLM)**: Cluster Operators and OLM-managed Operators are updated as part of or alongside cluster updates.
- **Machine Config Operator (MCO)**: Node updates are orchestrated by the MCO, which drains and reboots nodes during the update process.

## Exam-Relevant Points
- OCP cluster updates are **non-disruptive** — the cluster remains online during the update process.
- The terms "update" and "upgrade" are used interchangeably in OCP documentation.
- OCP 4.x uses an **in-place update model**, unlike OCP 3.x which required more manual intervention.

