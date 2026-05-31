---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis
source: sources/en-documentation-openshift_container_platform-417-html-security_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:51

## Overview
This is the landing page for the Security APIs reference guide in OpenShift Container Platform 4.17. It serves as an index to the security-related API objects and their detailed specifications. The page itself contains minimal content, acting as an entry point to deeper API documentation.

## Key Concepts
- OpenShift Container Platform exposes **Security APIs** as a distinct category of API objects
- Security APIs are documented as part of the formal API reference (not just user guides), meaning they follow Kubernetes-style API object patterns (GVK: Group, Version, Kind)
- The Security APIs section is versioned per OCP release (4.17 in this case)

## Commands and Syntax
No specific commands or syntax are provided on this landing page. Security API objects would typically be interacted with via:
```bash
oc get <security-resource>
oc describe <security-resource> <name>
oc api-resources | grep security
```

## Relationships
- **Kubernetes API model**: Security APIs follow the same declarative resource model as all OCP/K8s APIs
- **Related API categories**: Networking APIs (NetworkPolicy), RBAC APIs (Role, ClusterRole), and OAuth APIs all intersect with security concerns
- **Security Context Constraints (SCCs)**: A key OCP-specific security API object that controls pod permissions
- **CertificateSigningRequest, Secret**: Core K8s security primitives that may appear under this category

## Exam-Relevant Points
- Security APIs exist as a **distinct API category** in OpenShift — know that security is managed declaratively through API objects, not just CLI commands
- Be aware that OCP has security-specific API objects beyond what upstream Kubernetes provides (e.g., SCCs, OAuth resources)
- API reference docs are version-specific — API objects can change between OCP releases

