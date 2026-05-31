---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security/index
source: sources/en-documentation-openshift_container_platform-417-html-network_security-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:41

## Overview
This is the landing page for the Network Security section of OpenShift Container Platform 4.17 documentation. It covers how to implement and manage network security features, specifically network policies and egress firewalls, within an OpenShift cluster.

## Key Concepts
- **Network policies** — Rules that control traffic flow between pods and namespaces within the cluster (east-west traffic control)
- **Egress firewalls** — Controls on outbound traffic leaving the cluster to external destinations (north-south traffic control)
- Network security is a distinct documentation category in OpenShift, separate from general networking configuration

## Commands and Syntax
No specific commands or syntax are provided on this index page. The detailed content is in sub-pages covering network policies and egress firewall configuration.

## Relationships
- **Networking** — Network security builds on top of the cluster's SDN/OVN-Kubernetes networking layer
- **RBAC / Security** — Network policies complement role-based access control by adding network-level isolation
- **Egress traffic** — Egress firewalls relate to egress IPs and egress routers for controlling outbound cluster traffic
- **Multi-tenancy** — Network policies are a key mechanism for tenant isolation in shared clusters

## Exam-Relevant Points
- Network security in OpenShift is primarily implemented through **network policies** (ingress/egress pod traffic rules) and **egress firewalls** (cluster-to-external traffic rules)
- These are two distinct mechanisms: network policies operate at the pod/namespace level; egress firewalls operate at the cluster/namespace egress boundary
- Understanding the difference between network policies and egress firewalls is a common exam topic
- This section applies to OCP 4.17 (and the feature set is consistent across 4.x releases)

