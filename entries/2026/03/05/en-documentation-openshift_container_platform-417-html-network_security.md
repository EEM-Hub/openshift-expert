---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_security
source: sources/en-documentation-openshift_container_platform-417-html-network_security.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:43

## Overview
This is the landing page for the Network Security section of OpenShift Container Platform 4.17 documentation. It covers how to implement and manage network security features, including network policies and egress firewalls, in OpenShift Container Platform.

## Key Concepts
- **Network policies** — rules that control traffic flow between pods and namespaces within the cluster
- **Egress firewalls** — controls governing outbound traffic from the cluster to external destinations
- Network security is a distinct documentation category in OCP, separate from general networking configuration

## Commands and Syntax
No specific commands or syntax are provided on this index page. The substantive content is in the child pages covering:
- Network policy creation and management
- Egress firewall configuration

## Relationships
- Falls under the broader **Networking** domain in OpenShift
- Related to **SDN/OVN-Kubernetes** network plugins, which implement the policy enforcement
- Connects to **RBAC and security** — network policies complement role-based access controls
- Related to **ingress/egress routing** — egress firewalls control outbound traffic while ingress controllers handle inbound
- Related to **multi-tenancy** — network policies are a key mechanism for tenant isolation

## Exam-Relevant Points
- Network security in OCP is primarily implemented through **network policies** (ingress/egress rules at the pod level) and **egress firewalls** (cluster-level outbound filtering)
- These are two distinct mechanisms: network policies operate at the Kubernetes/namespace level; egress firewalls operate at the cluster network level
- This is a top-level documentation section, indicating network security is a significant exam topic area

