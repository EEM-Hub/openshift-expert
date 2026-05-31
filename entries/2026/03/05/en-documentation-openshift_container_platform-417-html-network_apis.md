---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/network_apis
source: sources/en-documentation-openshift_container_platform-417-html-network_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 15:33

## Overview
This is the landing page for the Network APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the detailed specifications of network-related API objects available in the platform. The page itself contains minimal content beyond navigation.

## Key Concepts
- OpenShift Container Platform exposes **network API objects** as Kubernetes custom resources that can be managed via the API server
- Network APIs are a distinct category of APIs in OpenShift, separate from other API groups (e.g., Security, Storage, Machine)
- The reference covers API object specifications — fields, types, required values, and status subresources

## Commands and Syntax
No specific commands or syntax provided on this landing page. Network API objects are typically interacted with via:
```bash
oc get <network-api-resource>
oc describe <network-api-resource> <name>
oc apply -f <network-api-manifest>.yaml
```

## Relationships
- **Networking Operator**: Many network API objects are managed by the Cluster Network Operator (CNO)
- **SDN/OVN-Kubernetes**: Network API objects configure the underlying network plugin (OVN-Kubernetes is the default in 4.17)
- **Related API groups**: Connects to Ingress, Route, Service, NetworkPolicy, and EgressFirewall resources
- **Cluster configuration**: Network APIs define cluster-wide and namespace-scoped networking behavior

## Exam-Relevant Points
- Network APIs are a formal API category in OpenShift with versioned specifications
- Understanding which network resources are cluster-scoped vs namespace-scoped is important
- OpenShift 4.17 network APIs extend Kubernetes networking with additional objects (e.g., EgressNetworkPolicy, IngressController)
- API version compatibility: available across multiple OCP versions (3.x through 4.17)

