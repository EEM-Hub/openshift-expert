---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.21/html/security_and_compliance
source: sources/en-documentation-openshift_container_platform-421-html-security_and_compliance.md
---
# Overview

**Date:** 2026-03-05
**Time:** 17:56

## Overview
This is the landing page for the **Security and compliance** section of OpenShift Container Platform 4.21 documentation. It serves as an index for topics covering container security, certificate configuration, and encryption for securing OpenShift clusters. The page itself contains no substantive technical content beyond framing the section's scope.

## Key Concepts
- **Container security** — securing containerized workloads running on OpenShift
- **Certificate management** — configuring TLS/SSL certificates for cluster components and applications
- **Encryption** — enabling encryption (at rest and in transit) to protect cluster data
- The section applies to OCP 4.21 and addresses security at the platform level (not application-level security exclusively)

## Commands and Syntax
No commands or configuration syntax are provided on this index page. Specific commands will appear in the child pages covering individual security topics.

## Relationships
- Parent topic of all security-related subtopics in OCP docs, including:
  - Certificate management (custom certificates, API server certs, ingress certs)
  - Encryption at rest (etcd encryption)
  - Security Context Constraints (SCCs)
  - Compliance operator
  - Container security (pod security, image signing)
- Connects to **cluster administration** (security policies are configured by cluster admins)
- Connects to **networking** (TLS termination, encryption in transit)
- Connects to **authentication and authorization** (identity providers, RBAC)

## Exam-Relevant Points
- OpenShift security spans three domains: **container security**, **certificate configuration**, and **encryption** — know all three
- Security and compliance is a distinct exam domain; expect questions on SCCs, certificate rotation, and etcd encryption
- This is an OCP 4.21 reference — version-specific features or defaults may differ from earlier versions

