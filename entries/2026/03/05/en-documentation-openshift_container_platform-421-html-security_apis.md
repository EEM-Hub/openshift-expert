---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/security_apis
source: sources/en-documentation-openshift_container_platform-421-html-security_apis.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:57

## Overview
This is the landing page for the OpenShift Container Platform 4.21 Security APIs reference guide. It serves as an index to the API objects related to security within OpenShift, covering their specifications and usage.

## Key Concepts
- **Security APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., networking, storage, operator APIs).
- These APIs govern security-related resources and configurations within an OpenShift cluster.
- Common Security API objects in OpenShift include:
  - **SecurityContextConstraints (SCCs)** — control pod security policies (what a pod can/cannot do)
  - **CertificateSigningRequests** — manage TLS certificate lifecycle
  - **RangeAllocation** — track UID/GID range assignments for namespaces
  - **PodSecurityPolicyReview / PodSecurityPolicySelfSubjectReview** — evaluate pod security compliance

## Commands and Syntax
No specific commands on this index page. Security API objects are typically managed via:
```bash
oc get scc
oc describe scc <name>
oc adm policy add-scc-to-user <scc> <user>
oc api-resources --api-group=security.openshift.io
```

## Relationships
- **SecurityContextConstraints** connect to pod scheduling, RBAC, and workload security.
- Security APIs interact with **authentication and authorization APIs** (OAuth, RBAC).
- Related to **certificate management** (ingress, service serving certs).
- Ties into **compliance and hardening** topics for cluster security posture.

## Exam-Relevant Points
- Security APIs are part of the `security.openshift.io` API group — know this group name.
- SCCs are the primary OpenShift-specific security API object and a frequent exam topic.
- OpenShift Security APIs extend Kubernetes-native security primitives (e.g., PodSecurity admission) with OpenShift-specific controls.
- Understanding which Security API objects exist and their purpose is important for troubleshooting access/permission issues.

