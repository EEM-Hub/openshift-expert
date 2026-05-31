---
source_url: https://docs.redhat.com/en/documentation/openshift_container_platform/4.17/html/security_apis/index
source: sources/en-documentation-openshift_container_platform-417-html-security_apis-index.md
---
# Overview

**Date:** 2026-03-05
**Time:** 16:49

## Overview
This is the reference landing page for OpenShift Container Platform 4.17 Security API objects. It serves as an index to the detailed specifications of security-related API resources available in the platform.

## Key Concepts
- **Security APIs** are a distinct category of API objects in OpenShift Container Platform, separate from other API groups (e.g., networking, storage, build).
- These APIs define the programmable interfaces for managing security-related resources in an OpenShift cluster.
- The page covers OCP 4.17 specifically, though security APIs exist across versions (3.x through 4.x).

## Commands and Syntax
No specific commands or configuration syntax are provided on this landing page. Security API objects would typically be interacted with via:
- `oc get <resource>` / `oc describe <resource>` for querying
- `oc create -f <manifest.yaml>` / `oc apply -f <manifest.yaml>` for creating/updating
- The Kubernetes API server endpoints (e.g., `/apis/security.openshift.io/v1/`)

## Relationships
- **Security API group** (`security.openshift.io`) includes resources like `SecurityContextConstraints` (SCCs), which govern pod security policies.
- Related to **RBAC APIs** — security APIs define constraints, RBAC controls who can use them.
- Related to **OAuth APIs** — authentication/authorization is a sibling security domain.
- Connected to **Pod Security Admission** — the upstream Kubernetes mechanism that SCCs extend.

## Exam-Relevant Points
- OpenShift has a dedicated **Security API group** distinct from core Kubernetes security primitives.
- Know that Security APIs are documented as their own category — expect questions that distinguish security API objects from other API groups.
- `SecurityContextConstraints` (SCCs) are the most prominent security API resource and are unique to OpenShift (not present in vanilla Kubernetes).
- Security APIs are versioned and available through the `security.openshift.io` API group.

