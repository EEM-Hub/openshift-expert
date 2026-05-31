---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/etcd
source: sources/en-documentation-openshift_container_platform-421-html-etcd.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:39

## Overview
This is the landing page for the etcd documentation section in OpenShift Container Platform 4.21. It introduces etcd as the component responsible for cluster configuration storage and resiliency, with the section focused on "providing redundancy with etcd."

## Key Concepts
- **etcd** is the key-value store that backs all OpenShift Container Platform cluster state and configuration
- etcd provides **redundancy** and **resiliency** for the cluster — if etcd fails, the cluster loses its source of truth
- etcd runs on **control plane nodes** (masters) and forms a quorum-based cluster
- The section is framed around ensuring a "reliable approach to cluster configuration and resiliency"

## Commands and Syntax
No commands appear on this landing page — they are contained in the sub-pages (backup/restore, replacing members, etc.).

## Relationships
- **Control plane nodes**: etcd runs exclusively on control plane (master) nodes
- **Kubernetes API server**: kube-apiserver reads/writes all cluster state to etcd; etcd health directly affects API availability
- **Cluster operators**: the etcd cluster operator manages the etcd lifecycle
- **Backup and disaster recovery**: etcd backup is the primary mechanism for cluster-level disaster recovery
- **Installation**: etcd topology (stacked vs. external) is determined at install time

## Exam-Relevant Points
- etcd is the **sole persistent store** for all Kubernetes and OpenShift cluster objects
- A quorum of etcd members (majority) must be available for the cluster to function — losing quorum means the cluster becomes read-only or unavailable
- For a 3-node control plane, you can tolerate **1 etcd member failure**; for 5 nodes, **2 failures**
- etcd **backup and restore** is a critical operational skill — the primary way to recover a cluster from catastrophic failure
- etcd runs as **static pods** on control plane nodes, managed by the cluster etcd operator

