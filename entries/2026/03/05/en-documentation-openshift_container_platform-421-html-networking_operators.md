---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/networking_operators
source: sources/en-documentation-openshift_container_platform-421-html-networking_operators.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:50

## Overview
This is a landing page for the Networking Operators section of OpenShift Container Platform 4.21 documentation. It covers the installation, configuration, and management of various networking-related Operators in OpenShift Container Platform. The page itself is a top-level index with minimal content, serving as an entry point to sub-topics.

## Key Concepts
- **Networking Operators** are a category of Operators in OpenShift dedicated to managing network functionality
- OpenShift Container Platform uses the Operator pattern to manage networking components (rather than static configuration or standalone daemons)
- This section spans multiple sub-pages covering different networking-specific Operators
- Applies to OCP 4.21 (and the documentation notes version availability varies)

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page.

## Relationships
- **Operators framework**: Networking Operators are managed through the OCP Operator lifecycle (OLM or cluster Operators)
- **Cluster networking**: These Operators implement and manage the CNI plugins, ingress, DNS, and other network services that underpin cluster networking
- **Sub-topics likely include**: Cluster Network Operator (CNO), DNS Operator, Ingress Operator, MetalLB Operator, SR-IOV Network Operator, and potentially others like the External DNS Operator
- Connects to broader networking documentation (network policy, routes, services, load balancing)

## Exam-Relevant Points
- OpenShift manages networking through **Operators** — understanding which Operator controls which networking function is key
- Networking Operators are distinct from application-level Operators and are typically cluster-scoped
- The Operator-based approach means networking components are declaratively managed and self-healing

